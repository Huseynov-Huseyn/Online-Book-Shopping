# 📚 Online Book Shopping

A full-stack book management and e-commerce application with a Java backend and a vanilla JavaScript frontend. Built for performance, scalability, and a smooth user experience.

---

## 🚀 Features

- 🔍 **Search** — Real-time book search by title, author, or category
- 🗂️ **Filtering** — Filter books by genre, price range, and availability
- 🔃 **Sorting** — Sort results by price, title, or date added
- 📄 **Pagination** — Efficient data loading with paginated results
- 🛒 **Shopping Cart** — Add, remove, and manage items in cart
- 💾 **Backend Persistence** — All data is handled and stored server-side

---

## 🛠️ Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | HTML5, CSS3, JavaScript (Vanilla)   |
| Backend    | Java 21, Spring Boot 3, Spring Security (JWT), Spring Data JPA |
| Database   | H2                                  |
| Build      | Gradle                              |
| License    | MIT                                 |

---

## 📁 Project Structure

```
Online-Book-Shopping/
├── Backend/                  # Java backend (API, data handling, persistence)
├── Frontend/
│   └── Main/                 # HTML, CSS, JavaScript source files
├── .gitignore
├── LICENSE
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- JDK 21
- A modern web browser
- (Optional) A local server for the frontend (e.g. Live Server, Apache Tomcat)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Huseynov-Huseyn/Online-Book-Shopping.git
cd Online-Book-Shopping
```

**2. Run the Backend**

```bash
cd Backend
sh gradlew bootRun       # Windows: gradlew.bat bootRun
```

The API runs on `http://localhost:8080`, with Swagger UI at `/swagger-ui.html`.

> Make sure the backend server is running before opening the frontend.

**3. Open the Frontend**

Open `Frontend/Main/index.html` in your browser, or serve it with a local development server:

```bash
# Example using Python
cd Frontend/Main
python -m http.server 3000
```

Then navigate to `http://localhost:3000` in your browser.

---

## 📸 Screenshots

<img width="1913" height="936" alt="image" src="https://github.com/user-attachments/assets/31f8d297-79ae-44a7-b6f0-c2fe90ce8c1e" />

---

## 🤝 Contributing

Contributions are welcome! To get started:

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 👤 Author

**Huseyn Huseynov**  
GitHub: [@Huseynov-Huseyn](https://github.com/Huseynov-Huseyn)
