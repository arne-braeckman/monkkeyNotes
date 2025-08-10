Here is the full architecture document for Monkkeynotes in Markdown format, as a single cohesive response.

-----

### Monkkeynotes Fullstack Architecture Document

#### **Introduction**

This document outlines the complete full-stack architecture for Monkkeynotes, including backend systems, frontend implementation, and their integration. It serves as a single source of truth to guide AI-driven development, ensuring consistency across the entire technology stack. This unified approach combines what would traditionally be separate backend and frontend architecture documents, which streamlines the development process for modern full-stack applications.

-----

#### **High Level Architecture**

  * **Technical Summary:** The system will use a **monorepo** structure with a **monolithic service architecture** to prioritize performance and simplicity for a single user. We will use a modern, fast tech stack with a clear separation of concerns between the frontend and backend. The user will interact with a web-responsive UI that communicates with a single backend service.
  * **Platform and Infrastructure Choice:** Given the single-user focus and need for simplicity, a **self-hosted deployment** on a single server is recommended. This allows for full control and avoids the complexities of cloud-native services like AWS or GCP. We can use Docker for containerization to ensure a consistent environment.
  * **Repository Structure:** A **Monorepo** is the ideal choice for this project. It will house both the frontend and backend code in a single repository, simplifying code sharing and dependency management. Tools like `npm workspaces` can be used for this.
  * **Architecture Diagram:**

<!-- end list -->

```mermaid
graph TD
    User --> |HTTP/S| Frontend[Web Browser Frontend]
    Frontend --> |REST API| Backend[Monolithic Backend Service]
    Backend --> Database[(Database)]
    subgraph Single Server
        Backend
        Database
    end
```

-----

#### **Tech Stack**

This is the definitive technology selection for the entire project. All development will adhere to these choices.

| Category             | Technology   | Version         | Purpose                                     | Rationale                                           |
| -------------------- | ------------ | --------------- | ------------------------------------------- | --------------------------------------------------- |
| **Frontend Language**| TypeScript   | 5.x             | Primary frontend language                   | Provides strong typing and prevents common errors.  |
| **Frontend Framework**| React        | 18.x            | UI framework                                | Component-based, vast ecosystem, and community support. |
| **UI Component Library**| Headless UI  | 1.x             | Unstyled components for accessibility       | Provides a strong foundation without dictating visual style. |
| **State Management** | Zustand      | 4.x             | Local and global state management           | Simple, fast, and unopinionated library.            |
| **Backend Language** | TypeScript   | 5.x             | Primary backend language                    | Consistent language across the stack.                 |
| **Backend Framework** | Express.js   | 4.x             | Backend framework                           | Lightweight, minimalist, and high-performance.        |
| **API Style** | REST API     | 1.0             | Communication between frontend and backend | Standard and well-understood pattern.               |
| **Database** | SQLite       | 3.x             | Persistent storage                          | Simple, serverless, and fast for a single user.     |
| **Authentication** | Passport.js  | 0.x             | User authentication                         | Provides robust and flexible authentication middleware. |
| **Styling** | Tailwind CSS | 3.x             | Utility-first CSS framework                 | Rapid UI development and responsive design.         |
| **Testing** | Jest         | 29.x            | All-in-one testing solution                 | Widely used, fast, and integrated with React.       |
| **Build/Bundler** | Vite         | 5.x             | Frontend build tool                         | Fast development server and optimized build process. |

-----

#### **Data Models**

Here are the core data models for Monkkeynotes.

  * **User**

      * **Purpose:** Represents the single user of the application.
      * **Key Attributes:** `id` (string), `username` (string), `passwordHash` (string).
      * **TypeScript Interface:**

    <!-- end list -->

    ```typescript
    interface User {
      id: string;
      username: string;
    }
    ```

      * **Relationships:** A User has many Notes.

  * **Note**

      * **Purpose:** Represents a single rich-text note created by the user.
      * **Key Attributes:** `id` (string), `userId` (string), `title` (string), `content` (string), `tags` (string[]), `isArchived` (boolean), `createdAt` (Date), `updatedAt` (Date).
      * **TypeScript Interface:**

    <!-- end list -->

    ```typescript
    interface Note {
      id: string;
      userId: string;
      title: string;
      content: string;
      tags: string[];
      isArchived: boolean;
      createdAt: Date;
      updatedAt: Date;
    }
    ```

      * **Relationships:** A Note belongs to a User.

-----

#### **API Specification**

The API will be a RESTful interface to manage notes and user data.

```yaml
openapi: 3.0.0
info:
  title: Monkkeynotes API
  version: 1.0.0
  description: API for managing notes and user authentication.
servers:
  - url: /api
paths:
  /notes:
    get:
      summary: Retrieve all notes
      responses:
        '200':
          description: A list of notes
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Note'
    post:
      summary: Create a new note
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/NoteInput'
      responses:
        '201':
          description: Note created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Note'
  /notes/{id}:
    get:
      summary: Retrieve a single note by ID
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: A single note
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Note'
        '404':
          description: Note not found
    put:
      summary: Update an existing note
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/NoteInput'
      responses:
        '200':
          description: Note updated successfully
        '404':
          description: Note not found
    delete:
      summary: Delete a note
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      responses:
        '204':
          description: Note deleted successfully
        '404':
          description: Note not found
components:
  schemas:
    Note:
      type: object
      properties:
        id:
          type: string
        userId:
          type: string
        title:
          type: string
        content:
          type: string
        tags:
          type: array
          items:
            type: string
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time
    NoteInput:
      type: object
      properties:
        title:
          type: string
        content:
          type: string
        tags:
          type: array
          items:
            type: string
```

-----

#### **Unified Project Structure**

A recommended monorepo project structure that accommodates both the frontend and backend.

```text
monkkeynotes/
├── apps/
│   ├── web/                     # Frontend application (React)
│   │   ├── public/              
│   │   ├── src/                 
│   │   │   ├── api/             # API client services
│   │   │   ├── assets/          
│   │   │   ├── components/      # UI components
│   │   │   ├── pages/           # Page components/routes
│   │   │   ├── store/           # Zustand state store
│   │   │   ├── styles/          
│   │   │   └── utils/           
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── vite.config.ts
│   └── server/                  # Backend application (Express)
│       ├── src/
│       │   ├── controllers/     # API route handlers
│       │   ├── database/        # Database setup and migrations
│       │   ├── middleware/      # Express middleware
│       │   ├── models/          # Data models and schemas
│       │   ├── routes/          # API route definitions
│       │   ├── services/        # Business logic
│       │   └── index.ts         # Server entry point
│       ├── package.json
│       └── tsconfig.json
├── packages/
│   ├── shared/                   # Shared types and utilities
│   │   ├── src/
│   │   │   ├── types.ts          # TypeScript interfaces
│   │   │   └── utils.ts
│   │   └── package.json
├── docs/                         # Project documentation
│   ├── prd.md
│   └── fullstack-architecture.md
├── .gitignore
├── package.json                   # Root package.json
└── README.md
```
