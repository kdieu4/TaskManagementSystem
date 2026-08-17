```mermaid
erDiagram
    USERS ||--o{ PROJECT_MEMBERS : "is member"
    PROJECTS ||--|{ PROJECT_MEMBERS : "has members"
    
    USERS ||--o{ TASK_ASSIGNEES : "is assigned"
    TASKS ||--|{ TASK_ASSIGNEES : "has assignees"
    
    TASK_TYPES ||--|{ TASKS : "categorizes"
    PROJECTS ||--|{ TASKS : "contains"
    STATES ||--o{ TASKS : "defines status of"
    PROJECTS ||--|{ STATES : "configures"
    
    PROJECTS ||--|{ TASK_ACTIVITIES : "tracks in"
    TASKS ||--|{ TASK_ACTIVITIES : "logs history for"
    USERS ||--o{ TASK_ACTIVITIES : "performs"
    
    PROJECTS ||--o{ NOTIFICATIONS : "generates in"
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ NOTIFICATIONS : "triggers"
    
    USERS ||--o{ EMAIL_NOTIFICATION_LOGS : "receives email"
    USERS ||--o{ EMAIL_NOTIFICATION_LOGS : "triggers email"

    USERS ||--o{ PROJECTS : "creates"
    USERS ||--o{ PROJECTS : "updates"
    USERS ||--o{ PROJECT_MEMBERS : "creates"
    USERS ||--o{ PROJECT_MEMBERS : "updates"
    USERS ||--o{ TASKS : "creates"
    USERS ||--o{ TASKS : "updates"
    USERS ||--o{ TASK_ASSIGNEES : "creates"
    USERS ||--o{ TASK_ASSIGNEES : "updates"
    USERS ||--o{ STATES : "creates"
    USERS ||--o{ STATES : "updates"
    USERS ||--o{ TASK_TYPES : "creates"
    USERS ||--o{ TASK_TYPES : "updates"
    USERS ||--o{ TASK_ACTIVITIES : "creates"
    USERS ||--o{ TASK_ACTIVITIES : "updates"
    USERS ||--o{ NOTIFICATIONS : "creates"
    USERS ||--o{ NOTIFICATIONS : "updates"
    USERS ||--o{ EMAIL_NOTIFICATION_LOGS : "creates"
    USERS ||--o{ EMAIL_NOTIFICATION_LOGS : "updates"

    USERS {
        uuid id PK
        varchar first_name
        varchar last_name
        varchar email
        varchar phone_number
        varchar password
        varchar avatar_id
        varchar avatar_url
        bool is_superuser
        bool is_active
        bool is_email_verified
        varchar user_time_zone
        date created_at
        date updated_at
        date masked_at
    }
    PROJECTS {
        uuid id PK
        varchar name
        varchar description
        varchar network
        varchar identifier
        bool is_time_tracking
        uuid created_by_id FK
        uuid updated_by_id FK
        uuid project_lead_id FK
        uuid default_asignee_id FK
        date archived_in
        date created_at
        date updated_at
        date deleted_at
    }
    PROJECT_MEMBERS {
        uuid id PK
        varchar comment
        int role
        uuid member_id FK
        uuid project_id FK
        uuid created_by_id FK
        uuid updated_by_id FK
        int sort_order
        json preferences
        bool is_active
        date created_at
        date updated_at
        date deleted_at
    }
    TASKS {
        uuid id PK
        varchar name
        varchar description
        varchar priority
        int sequence_id 
        date start_date
        date target_date
        date completed_date
        int sort_order
        uuid project_id FK
        uuid state_id FK
        uuid type_id FK
        bool is_draft
        date archived_at
        uuid created_by_id FK
        uuid updated_by_id FK
        date created_at
        date updated_at
        date deleted_at
    }
    TASK_ASSIGNEES {
        uuid id PK
        uuid assignee_id FK
        uuid task_id FK
        uuid project_id FK
        uuid created_by_id FK
        uuid updated_by_id FK
        date created_at 
        date updated_at
        date deleted_at
    }
    STATES {
        uuid id PK
        varchar name
        varchar description
        int sequence
        varchar group
        bool default
        bool is_triage
        uuid project_id FK
        uuid created_by_id FK
        uuid updated_by_id FK
        date created_at 
        date updated_at
        date deleted_at
    }
    TASK_TYPES {
        uuid id PK
        varchar name
        varchar description
        bool is_default
        bool is_epic
        int level
        uuid created_by_id FK
        uuid updated_by_id FK
        date created_at 
        date updated_at
        date deleted_at
    }
    TASK_ACTIVITIES {
        uuid id PK
        varchar verb
        varchar field
        varchar old_value
        varchar new_value
        varchar comment
        varchar[] attachments
        float epoch
        uuid task_id FK
        uuid project_id FK
        uuid created_by_id FK
        uuid updated_by_id FK
        date created_at 
        date updated_at
        date deleted_at
    }
    NOTIFICATIONS {
        uuid id PK
        varchar title
        varchar sender
        json data
        json message
        uuid entity_identifier
        varchar entity_name
        uuid receiver_id FK
        uuid triggered_id FK
        uuid project_id FK
        date read_at
        date snoozed_at
        date archived_at 
        uuid created_by_id FK
        uuid updated_by_id FK
        date created_at 
        date updated_at
        date deleted_at
    }
    EMAIL_NOTIFICATION_LOGS {
        uuid id PK
        varchar entity_name
        uuid entity_identifier
        uuid project_id FK
        json data
        varchar old_value
        varchar new_value
        uuid received_id FK
        uuid triggered_id FK
        date processed_at
        date sent_at
        uuid created_by_id FK
        uuid updated_by_id FK
        date created_at 
        date updated_at
        date deleted_at
    }

```