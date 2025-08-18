# MBOSEPrep (Static Demo)

This is a single-file demo app you can host on GitHub Pages.

## Features
- Sign up / Sign in with roles: student, teacher, admin
- Special codes for teacher/admin (change inside index.html)
- MCQ practice for students
- Teacher/Admin: add/edit/delete MCQs
- Sample papers: upload (stored in browser localStorage) and download
- AI Study Assistant (OpenAI) — key is embedded for demo

## Notes
- Data is saved in browser `localStorage` of whoever is using it. Clearing browser data will reset.
- The special codes are client-side only; for real security, use a backend.
