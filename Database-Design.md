erDiagram
    users {
        uuid id PK
        text full_name
        text avatar_url
        timestamptz created_at
    }
    artists {
        uuid id PK
        text name
        text image_url
        uuid uploader_id FK
        timestamptz created_at
    }
    albums {
        uuid id PK
        text title
        date release_date
        text cover_image_path
        uuid uploader_id FK
        timestamptz created_at
    }
    album_artists {
        uuid album_id PK, FK
        uuid artist_id PK, FK
    }
    songs {
        bigint id PK
        text title
        uuid album_id FK
        integer track_number
        text song_path
        uuid uploader_id FK
        timestamptz created_at
    }
    playlists {
        uuid id PK
        uuid user_id FK
        text title
        boolean is_favourites
        timestamptz created_at
    }
    playlist_songs {
        uuid playlist_id PK, FK
        bigint song_id PK, FK
        integer position
        timestamptz added_at
    }

    users ||--o{ albums : "uploads"
    users ||--o{ songs : "uploads"
    users ||--o{ playlists : "owns"
    users ||--o{ artists : "manages"
    albums ||--o{ songs : "contains"
    albums ||--o{ album_artists : "has"
    artists ||--o{ album_artists : "credited on"
    playlists ||--o{ playlist_songs : "includes"
    songs ||--o{ playlist_songs : "appears in"