# TaskManagerApp
Simple Android Task Manager App - Mobile Application Development Assignment 03

# Task Manager App

## App Description

This is a simple Android Task Manager application developed for the Mobile Application Development mini project.

The application allows users to:
- Add new tasks
- View saved tasks
- Mark tasks as completed
- Delete tasks

The data is stored locally and remains available even after restarting the application.

---

## Technical Implementation

- Language: Java
- Architecture: MVVM (Model-View-ViewModel)
- Data Persistence: SharedPreferences
- UI Component: RecyclerView
- Minimum SDK: API 26
- No internet dependency

---

## Design Choices

1. MVVM Architecture  
   ViewModel is used to manage UI-related data in a lifecycle-aware way.  
   This ensures proper state handling during screen rotation.

2. SharedPreferences  
   Used for simple local data storage since the application does not require complex database operations.

3. RecyclerView  
   Used to efficiently display a list of tasks.

4. Secure Coding Practices  
   - Used MODE_PRIVATE to protect stored data.  
   - Implemented input validation to prevent saving empty tasks.

---

## Screenshots!
[WhatsApp Image 2026-03-04 at 17 53 19](https://github.com/user-attachments/assets/b02dacdc-7db7-419c-9800-c5fd098f02d4)


g)

