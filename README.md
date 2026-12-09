# IPT Connectly Project
**API-Based Middleware for Content Management and User Interaction**

IPT Connectly is a Django and Django REST Framework (DRF) API-based middleware application designed to support user-generated content creation, social interaction (posts, comments, and likes), authentication, and role-based access control. It provides a modular backend foundation suitable for development, testing, and controlled environments.

---

## Documentation, Diagrams & Testing

- **Diagrams:** [View System, CRUD & RBAC Diagrams]([PASTE_DIAGRAM_LINK_HERE](https://docs.google.com/document/d/1LLPYiV2IG_u8lWGmDcS0JXQN92R0vcM4k9FAb-JvK0Q/edit?usp=sharing))
- **API Testing 1:** [View Postman Collection / Test Suite]([PASTE_TESTING_LINK_HERE](https://docs.google.com/document/d/1bbxXBAxszahsBB1q4Tpj1RfvC1WsG-zUT52PFI7PT7E/edit?usp=sharing))
- **API Testing 2:** [View Postman Collection / Test Suite]([[[PASTE_TESTING_LINK_HERE](https://docs.google.com/document/d/1bbxXBAxszahsBB1q4Tpj1RfvC1WsG-zUT52PFI7PT7E/edit?usp=sharing)](https://docs.google.com/document/d/1qGkSRfN_vJxKiw9dQzJ4_GJq1WqL9Etdg2q-N3qusDk/edit?usp=sharing)](https://docs.google.com/document/d/1qGkSRfN_vJxKiw9dQzJ4_GJq1WqL9Etdg2q-N3qusDk/edit?usp=sharing))
---

## Tech Stack

- **Backend Framework:** Python, Django, Django REST Framework (DRF)
- **Authentication:** Credential-based authentication (hashed passwords), Token/JWT auth, optional Google OAuth
- **Database & Caching:** Relational database (SQLite / PostgreSQL), Redis / Memcached / Django Cache (`DatabaseCache` or locmem)
- **Design Patterns:** Singleton (`Logger`, `ConfigManager`), Factory Pattern (Post creation)
- **API Testing:** Postman / REST Client

---

## Installation & Local Setup

1. **Clone the repository**
   `git clone <YOUR_REPO_URL>`
   `cd <YOUR_PROJECT_FOLDER>`

2. **Create and activate a virtual environment**
   `python -m venv venv`
   - **Windows:** `venv\Scripts\activate`
   - **macOS/Linux:** `source venv/bin/activate`

3. **Install dependencies**
   `pip install -r requirements.txt`

4. **Configure environment variables**
   Set required secrets, database settings, OAuth/JWT keys, and cache backend options in your `.env` or `settings.py` configuration before running migrations.

5. **Apply database migrations and run the server**
   `python manage.py migrate`
   `python manage.py runserver`

---

## Architecture & Design Patterns

- **Singleton Pattern (`Logger` & `ConfigManager`):** Ensures a single shared instance handles application logging and configuration across concurrent requests, preventing conflicting settings and maintaining consistent audit logs.
- **Factory Pattern (Object Creation):** Decouples post instantiation from API views by centralizing creation logic and input validation in a dedicated factory, improving modularity and maintainability.

---

## RBAC Implementation

Role-Based Access Control (RBAC) is implemented across multiple files in the `posts` app and Django project to control user permissions and access to resources:

1. **`permissions.py` (`posts` app)**  
   Defines custom Django REST Framework (DRF) permission classes:
   - **`IsAdminOrReadOnly`:** Allows only admin users to modify or delete posts/comments while permitting read access for others.
   - **`IsOwnerOrAdmin`:** Ensures that only the owner of a post/comment or an admin can edit or delete it.
   - **`CanViewPost`:** Controls visibility of posts based on privacy settings (such as public vs. private).

2. **`views.py` (`posts` app)**  
   Contains RBAC logic within API views and viewsets using `IsAuthenticated`, `IsAdminOrReadOnly`, `IsOwnerOrAdmin`, and `CanViewPost` permissions. Restricts `like` and `unlike` endpoints to authenticated users and grants admin users elevated privileges for modifying posts and comments.

3. **`models.py` (`posts` app)**  
   Supports ownership and access boundaries through model relationships, linking `Post` and `Comment` records to users via the `author` field and tracking post likes via a `ManyToManyField` paired with authenticated access.

4. **`urls.py` (`posts` app)**  
   Connects routes to DRF ViewSets and API views that enforce the configured permission classes.

5. **`serializers.py` (`posts` app)**  
   Controls field serialization and exposure so only permitted fields are returned based on user roles and access levels.

---

## Caching Implementation Overview

Caching is structured across configuration, views, serializers, models, and background tasks to reduce redundant database queries and improve response times:

1. **Django Settings Configuration (`settings.py`)**  
   Configures the caching backend (such as Redis, Memcached, or `DatabaseCache`) and cache settings for the project.

2. **Serializer-Level Caching (`posts/serializers.py`)**  
   Caches repeated computations and lookups in `PostSerializer` and `CommentSerializer`, such as `likes_count` and `liked_by_user`.

3. **Query Optimization in Models (`posts/models.py`)**  
   Uses caching or optimized queries in model helper methods—such as `total_likes()` on `Post`—to avoid repeated database queries.

4. **Middleware-Level Caching (`settings.py` — `MIDDLEWARE`)**  
   Adds `FetchFromCacheMiddleware` and `UpdateCacheMiddleware` to optimize eligible request-response cycles.

5. **API View Caching (`posts/views.py`)**  
   Applies Django's `cache_page` decorator on API endpoints serving posts and comments to reduce repeated view execution.

6. **Redis Integration for JWT & OAuth (`settings.py`)**  
   Configures token storage/handling under `SIMPLE_JWT` and OAuth settings using Redis to speed up authentication workflows.

7. **Celery Task Caching (If Implemented)**  
   Uses Django's caching framework to store results from background tasks (such as notifications or post-processing) for fast retrieval.

8. **Database QuerySet Caching (`posts/views.py`)**  
   Uses Django's low-level cache (`cache.get` and `cache.set`) when retrieving frequently accessed posts and comments.

---

## API Endpoints Reference

| Resource | Endpoint | HTTP Method | Required Permissions | Expected Status Codes |
| :--- | :--- | :--- | :--- | :--- |
| **Auth** | `/api/auth/register/` | `POST` | Public (`AllowAny`) | `201 Created`, `400 Bad Request` |
| **Auth** | `/api/auth/login/` | `POST` | Public (`AllowAny`) | `200 OK`, `400 Bad Request`, `401 Unauthorized` |
| **Auth** | `/api/auth/google/` | `POST` | Public (`AllowAny`) | `200 OK`, `400 Bad Request`, `401 Unauthorized` |
| **Auth** | `/api/auth/token/refresh/` | `POST` | Valid Refresh Token | `200 OK`, `401 Unauthorized` |
| **Auth** | `/api/auth/logout/` | `POST` | `IsAuthenticated` | `200 OK` / `205 Reset Content`, `401 Unauthorized` |
| **Posts** | `/api/posts/` | `GET` | `CanViewPost` | `200 OK`, `401 Unauthorized` |
| **Posts** | `/api/posts/` | `POST` | `IsAuthenticated` | `201 Created`, `400 Bad Request`, `401 Unauthorized` |
| **Posts** | `/api/posts/{id}/` | `GET` | `CanViewPost` | `200 OK`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **Posts** | `/api/posts/{id}/` | `PUT` / `PATCH` | `IsAuthenticated`, `IsOwnerOrAdmin` | `200 OK`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **Posts** | `/api/posts/{id}/` | `DELETE` | `IsAuthenticated`, `IsOwnerOrAdmin` | `204 No Content`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **Comments** | `/api/posts/{post_id}/comments/` | `GET` | `CanViewPost` | `200 OK`, `401 Unauthorized`, `404 Not Found` |
| **Comments** | `/api/posts/{post_id}/comments/` | `POST` | `IsAuthenticated`, `CanViewPost` | `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **Comments** | `/api/comments/{id}/` | `GET` | `CanViewPost` | `200 OK`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **Comments** | `/api/comments/{id}/` | `PUT` / `PATCH` | `IsAuthenticated`, `IsOwnerOrAdmin` | `200 OK`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **Comments** | `/api/comments/{id}/` | `DELETE` | `IsAuthenticated`, `IsOwnerOrAdmin` | `204 No Content`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **Likes** | `/api/posts/{id}/like/` | `POST` | `IsAuthenticated`, `CanViewPost` | `200 OK` / `201 Created`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **Likes** | `/api/posts/{id}/unlike/` | `DELETE` / `POST` | `IsAuthenticated`, `CanViewPost` | `200 OK` / `204 No Content`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |

---

## Scope & Known Limitations

- Built primarily for learning, academic coursework, API testing, and controlled/development environments.
- Certain production hardening items—such as enforced HTTPS/TLS in local setups, full RBAC coverage across every nested edge case, or extensive audit logging—may be scoped down or left optional depending on the branch or environment configuration.
