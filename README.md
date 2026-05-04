# DiscereNow Studio

## 🇺🇸 What is DiscereNow Studio?

DiscereNow Studio is a desktop application designed to transform structured Microsoft Word documents into fully functional digital learning courses.

It is part of the DiscereNow ecosystem and works as the processing layer of a **Word-to-SCORM/Web pipeline**, allowing instructional designers to create content in Word and convert it into interactive learning experiences.

The application reads `.docx` files structured with the DiscereNow methodology, parses learning blocks, and generates a complete course that can be exported as:

- SCORM 1.2 package (for LMS platforms)
- Static web application (for hosting)

---

## 🇧🇷 O que é o DiscereNow Studio?

O DiscereNow Studio é uma aplicação desktop desenvolvida para transformar documentos estruturados do Microsoft Word em cursos digitais completos.

Ele faz parte do ecossistema DiscereNow e atua como a camada de processamento de um fluxo **Word → SCORM/Web**, permitindo que designers instrucionais criem conteúdo no Word e convertam em experiências interativas.

A aplicação lê arquivos `.docx` estruturados com a metodologia DiscereNow, interpreta os blocos de aprendizagem e gera um curso completo que pode ser exportado como:

- Pacote SCORM 1.2 (para LMS)
- Aplicação web estática (para hospedagem)

---

## Installation

1. Go to the **Releases** section of this repository
2. Download the latest version (`.zip`)
3. Extract the contents
4. Run the executable file:
   - Windows: `DiscereNow Studio.exe`
   - macOS/Linux: corresponding build (when available)

No additional setup is required beyond extracting and running the application.

---

## ⚠️ Requirement: Node.js (npm)

DiscereNow Studio requires **Node.js** to be installed.

Node.js includes **npm**, which is necessary for generating SCORM and Web exports.

If Node.js is not installed, export features will not work.

Download here:  
https://nodejs.org/

After installation, restart your system or terminal.

---

## Basic Usage Tutorial

### 1. Prepare your content in Word

- Open Microsoft Word
- Use the **DiscereNow Template Builder for Word**
- Structure your content using predefined learning blocks
- Save the file as `.docx`

---

### 2. Import into DiscereNow Studio

- Open DiscereNow Studio
- Upload your `.docx` file
- The system will parse and display the course structure

---

### 3. Configure course settings

Fill in:

- Course name
- Description
- Introduction
- Keywords
- Cover image
- SCORM settings (version, completion mode)

---

### 4. Review the structure

- Navigate through chapters and lessons
- Validate content blocks
- Ensure formatting and hierarchy are correct

---

### 5. Apply visual themes

- Customize styles globally or per block
- Adjust visual identity as needed

---

### 6. Export the course

Choose one of the options:

#### SCORM Package

- Generates a SCORM 1.2 package ready for LMS upload

#### Web Version

- Generates a static site for hosting (Vercel, Netlify, etc.)

---

## Supported Learning Blocks

The system supports structured content such as:

- Text and paragraphs
- Image + text combinations
- Accordions
- Tabs
- Cards and flip cards
- Buttons
- Callouts
- Videos
- Quizzes (beta)

---

## ⚠️ Notes

- Only structured `.docx` files are supported
- Free-form Word documents may not work correctly
- Some features are still evolving

---

## Purpose

DiscereNow Studio is designed to simplify and accelerate the creation of digital learning experiences by leveraging a familiar tool (Word) and converting it into scalable e-learning outputs.
