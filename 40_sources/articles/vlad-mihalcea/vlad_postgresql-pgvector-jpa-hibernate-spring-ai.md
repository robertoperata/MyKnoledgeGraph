---
tags:
  - pgvector
  - hibernate
  - jpa
  - spring-ai
  - postgresql
  - embeddings
feature:
type: article
author: Vlad Mihalcea
source: https://vladmihalcea.com/postgresql-pgvector-jpa-hibernate-spring-ai/
date: 2026-12-01
---

# How to use PostgreSQL pgvector with JPA, Hibernate, and Spring AI

## Sunto

L'articolo mostra come integrare l'estensione **pgvector** di PostgreSQL con JPA, Hibernate e Spring AI per implementare ricerca semantica, sistemi di raccomandazione e Retrieval-Augmented Generation (RAG). Il punto di partenza è la libreria **Hypersistence Utils** (dalla versione 3.16.0), che fornisce il tipo `PostgreSQLVectorType` per mappare la colonna `vector` di PostgreSQL come attributo `float[]` di un'entità JPA.

**pgvector** è un'estensione di PostgreSQL che consente di memorizzare embedding vettoriali direttamente accanto ai dati di business. Un embedding è una rappresentazione numerica vettoriale di dati (testo, immagini), tale per cui testi con significato simile hanno embeddings vicini nello spazio vettoriale, indipendentemente dalla condivisione di parole chiave. L'estensione supporta diverse metriche di distanza (coseno, euclidea, prodotto interno negativo, taxicab) e due tipologie di indice: **HNSW** (Hierarchical Navigable Small World) e **IVFFlat**, entrambi utilizzabili per la ricerca dei nearest neighbor.

Il modello di dominio presentato comprende le entità `Post`, `PostComment`, `Tag` e `UserVote`. Gli attributi di embedding sono dichiarati come `float[]` e annotati con `@Type` di Hibernate, che delega la serializzazione/deserializzazione al `PostgreSQLVectorType`. La creazione dell'estensione pgvector deve avvenire prima delle tabelle, mentre gli indici HNSW vengono creati dopo, tramite script SQL separati configurati in Hibernate. Questo approccio sfrutta il meccanismo di schema-generation di Hibernate con i profili `jakarta.persistence.schema-generation.create-source`.

La generazione degli embedding avviene tramite **Spring AI** e il modello locale **Ollama** (`bge-m3` per gli embedding, `qwen3:8b` per il chat). Le chiamate di embedding vengono eseguite in batch al di fuori del ciclo di vita della connessione al database, per evitare di tenere una transazione aperta durante operazioni potenzialmente lente. Il metodo `findSimilarPosts` esegue una query native SQL che usa l'operatore di distanza coseno (`<=>`) per trovare i post più simili a un testo di query. I risultati vengono proiettati tramite un record `PostSearchResult` che espone titolo e distanza.

L'articolo approfondisce anche casi avanzati: la **ricerca filtrata** (combinando distanza vettoriale con clausole SQL standard come `EXISTS`), la **raccomandazione basata sui voti** (calcolando un vettore di interesse dell'utente come media degli embedding dei commenti con upvote), l'**aggiornamento degli embedding** quando il contenuto cambia (il dirty-checking di Hibernate rileva la modifica poiché viene sostituito il riferimento all'array `float[]`), e infine la **RAG**: i post più simili alla domanda dell'utente vengono recuperati come contesto e passati al modello di chat locale per generare una risposta che cita le fonti.

## Immagini

![Diagramma del modello di dominio con entità Post, PostComment, Tag e UserVote e le relative colonne embedding](https://vladmihalcea.com/wp-content/uploads/2026/11/PostgreSQLVectorTypeEntities.png)

## Codice

Mappatura dell'attributo embedding nell'entità `Post` con `PostgreSQLVectorType`:

```java
@Entity
@Table(name = "posts")
@TypeDef(name = "vector", typeClass = PostgreSQLVectorType.class)
public class Post {
    @Id
    private Long id;

    private String title;

    @Column(columnDefinition = "vector(1024)")
    @Type(type = "vector")
    private float[] embedding;

    // altri campi, getter e setter
}
```

Creazione dell'estensione pgvector e degli indici HNSW tramite script SQL di Hibernate:

```sql
-- Script eseguito prima della creazione delle tabelle
CREATE EXTENSION IF NOT EXISTS vector;

-- Script eseguito dopo la creazione delle tabelle
CREATE INDEX idx_posts_embedding ON posts USING hnsw (embedding vector_cosine_ops);
CREATE INDEX idx_post_comments_embedding ON post_comments USING hnsw (embedding vector_cosine_ops);
```

Query native per la ricerca per similarità coseno (nearest neighbor):

```java
@Query(value = """
    SELECT p.title, p.embedding <=> CAST(:embedding AS vector) AS distance
    FROM posts p
    ORDER BY distance
    LIMIT :limit
    """, nativeQuery = true)
List<PostSearchResult> findMostSimilar(
    @Param("embedding") float[] embedding,
    @Param("limit") int limit
);
```

Ricerca filtrata per tag con indicizzazione HNSW e iterative scan:

```java
@Query(value = """
    SELECT p.title, p.embedding <=> CAST(:embedding AS vector) AS distance
    FROM posts p
    WHERE EXISTS (
        SELECT 1 FROM post_tags pt
        JOIN tags t ON pt.tag_id = t.id
        WHERE pt.post_id = p.id AND t.name = :tag
    )
    ORDER BY distance
    LIMIT :limit
    """, nativeQuery = true)
List<PostSearchResult> findMostSimilarByTag(
    @Param("embedding") float[] embedding,
    @Param("tag") String tag,
    @Param("limit") int limit
);
```

Raccomandazione post basata sul vettore di interesse dell'utente (media degli embedding dei commenti con upvote):

```java
@Query(value = """
    SELECT p.title,
           p.embedding <=> (
               SELECT AVG(pc.embedding)
               FROM post_comments pc
               JOIN user_votes uv ON uv.post_comment_id = pc.id
               WHERE uv.user_id = :userId AND uv.score > 0
           ) AS distance
    FROM posts p
    WHERE NOT EXISTS (
        SELECT 1 FROM user_votes uv2
        WHERE uv2.user_id = :userId AND uv2.post_comment_id IN (
            SELECT id FROM post_comments WHERE post_id = p.id
        )
    )
    ORDER BY distance
    LIMIT :limit
    """, nativeQuery = true)
List<PostSearchResult> findRecommendedForUser(
    @Param("userId") Long userId,
    @Param("limit") int limit
);
```

Implementazione del metodo RAG: recupero dei post più simili come contesto per il modello di chat:

```java
public String answer(String question) {
    float[] questionEmbedding = embeddingModel.embed(question);
    List<PostSearchResult> context = postRepository.findMostSimilar(questionEmbedding, 3);

    String contextText = context.stream()
        .map(r -> "- " + r.title())
        .collect(Collectors.joining("\n"));

    String prompt = """
        Rispondi alla domanda basandoti sul seguente contesto:
        %s
        
        Domanda: %s
        """.formatted(contextText, question);

    return chatModel.call(prompt);
}
```

Configurazione Shell per scaricare i modelli Ollama necessari:

```shell
ollama pull bge-m3
ollama pull qwen3:8b
```
