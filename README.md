Here’s a complete README draft you can paste into your `README.md`. It presents the architecture and features as plans while you build them.

---

# Revision Doodle

Revision Doodle is a study and revision app designed to help students practise what they have learned instead of repeatedly rereading their notes.

Students will be able to create a project for each subject, upload notes, and practise with multiple-choice questions generated from those notes. The app will also track quiz performance and help students identify areas that need more revision.

## Project status

🚧 **Under development**

The project is currently focused on building the backend, starting with subject project management and PostgreSQL integration. The features and architecture described below are planned and may change during development.

## Planned features

- Create a separate project for each subject.
- Add an optional description to each project.
- Upload text-based PDF notes to a subject project.
- Extract text from uploaded notes.
- Generate multiple-choice questions using Grok.
- Take quizzes and view scores, correct answers, and explanations.
- Track performance across all subjects and within individual subjects.
- Identify strengths and topics that need more revision.
- Share a quiz link with friends through WhatsApp.
- Delete a subject project and its associated data after confirmation.

## Planned technology stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | React | Build the user interface |
| Backend | Python and FastAPI | Provide APIs and manage application logic |
| Database | PostgreSQL | Store projects, notes, questions, and quiz results |
| ORM | SQLModel | Define Python models and interact with the database |
| Database migrations | Alembic | Manage changes to the database structure |
| Question generation | Grok API | Generate questions from extracted notes |
| PDF storage | Local folder initially | Store uploaded PDF files during development |

## Planned architecture

```mermaid
flowchart TD
    Student["Student in browser"] --> Frontend["React frontend"]
    Frontend -->|API requests| Backend["FastAPI backend"]
    Backend --> Database["PostgreSQL database"]
    Backend --> Files["PDF file storage"]
    Backend --> Worker["Background question generation"]
    Worker --> Grok["Grok API"]
    Worker --> Database
```

### How the components work together

1. The student interacts with the **React frontend**.
2. The frontend sends requests to the **FastAPI backend**.
3. The backend validates requests and reads or writes data in **PostgreSQL**.
4. Uploaded PDFs are stored in a local folder during development. The database stores their metadata and extracted text.
5. Question generation runs in the background and sends extracted text to the **Grok API**.
6. The backend validates and stores generated questions so students can take quizzes.
7. Quiz attempts are recorded and used to calculate performance insights.

A separate worker and queue can be considered later if background processing needs grow.

## Planned application flow

1. Create a subject project, such as **DBMS**.
2. Upload text-based PDF notes to that project.
3. Extract the text and generate MCQs.
4. Review and answer the questions in a quiz.
5. View the score, correct answers, and explanations.
6. Track performance and identify topics for further revision.
7. Share a quiz link with friends through WhatsApp.

## Planned frontend pages

- **Dashboard:** View subject projects and overall performance.
- **Create project:** Add a subject name and optional description.
- **Project page:** View a subject’s notes, quizzes, and performance.
- **Upload notes:** Upload a PDF and check its processing status.
- **Quiz page:** Answer multiple-choice questions.
- **Results page:** View scores, correct answers, and explanations.
- **Shared quiz page:** Open and attempt a quiz using a shared link.

## Planned data model

| Entity | Purpose |
|---|---|
| **User** | Represents a student who owns projects. |
| **Project** | Represents a subject, such as DBMS. |
| **Note** | Stores a PDF’s metadata and extracted text, linked to a project. |
| **Quiz** | Groups questions for an attempt. |
| **Question** | Stores a question, answer options, the correct answer, explanation, and topic. |
| **Quiz attempt** | Records a participant’s answers and result. |

The exact relationships and fields will be decided as each feature is developed.

## Development roadmap

- [ ] Set up the FastAPI project and connect it to PostgreSQL.
- [ ] Create and list subject projects.
- [ ] Add project deletion with confirmation.
- [ ] Upload text-based PDF notes and extract their text.
- [ ] Create quizzes with manually added questions.
- [ ] Integrate Grok for question generation.
- [ ] Record quiz attempts and show results.
- [ ] Add subject-wise and overall performance tracking.
- [ ] Build and connect the React frontend.
- [ ] Add shared quiz links.
- [ ] Decide on user accounts and access to shared quizzes.

## Future considerations

- Support for scanned notes using OCR.
- Cloud storage for PDFs when the app is deployed.
- A rule-based question-generation fallback if Grok does not meet the project’s needs; its quality still needs investigation.
- A dedicated background worker and queue for larger workloads.

## Learning goals

This project is being built step by step to learn backend and full-stack development, including API design, database relationships, file uploads, background processing, AI integration, and frontend development.