```mermaid
erDiagram

USER {
    int id PK
    string username
    string email
    string password
}

PROFILE {
    int id PK
    int user_id FK
    string bio
    string skills
    string experience
    string profile_picture
}

POST {
    int id PK
    int user_id FK
    string content
    string created_at
}

LIKE {
    int id PK
    int user_id FK
    int post_id FK
}

COMMENT {
    int id PK
    int user_id FK
    int post_id FK
    string text
}

CONNECTION {
    int id PK
    int sender_id FK
    int receiver_id FK
    string status
}

JOB {
    int id PK
    int posted_by FK
    string title
    string description
    string location
}

APPLICATION {
    int id PK
    int user_id FK
    int job_id FK
    string resume
    string status
}

USER ||--|| PROFILE : has
USER ||--o{ POST : creates
USER ||--o{ COMMENT : writes
USER ||--o{ LIKE : gives

POST ||--o{ COMMENT : has
POST ||--o{ LIKE : has

USER ||--o{ JOB : posts
USER ||--o{ APPLICATION : applies
JOB ||--o{ APPLICATION : receives

USER ||--o{ CONNECTION : sends
USER ||--o{ CONNECTION : receives
```