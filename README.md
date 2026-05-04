# DiscereNow Studio

<p>
  <a href="#english">English</a> |
  <a href="#português-brasil">Português (Brasil)</a>
</p>

---

<a id="english"></a>

# DiscereNow Studio

## What is DiscereNow Studio?

DiscereNow Studio is a desktop application designed to transform structured Microsoft Word documents into fully functional digital learning courses.

It is part of the DiscereNow ecosystem and works as the processing layer of a **Word-to-SCORM/Web pipeline**, allowing instructional designers to create content in Word and convert it into interactive learning experiences.

The application reads `.docx` files structured with the DiscereNow methodology, parses learning blocks, and generates a complete course that can be exported as:

- SCORM 1.2 package for LMS platforms
- Static web application for hosting

## Installation

1. Go to the **Releases** section of this repository.
2. Download the latest version (`.zip`).
3. Extract the contents.
4. Run the executable file:
   - Windows: `DiscereNow Studio.exe`
   - macOS/Linux: corresponding build, when available.

No additional setup is required beyond extracting and running the application.

## Requirement: Node.js (npm)

DiscereNow Studio requires **Node.js** to be installed.

Node.js includes **npm**, which is necessary for generating SCORM and Web exports.

If Node.js is not installed, export features will not work.

Download Node.js here:  
https://nodejs.org/

After installation, restart your system or terminal.

## Basic Usage Tutorial

### 1. Prepare your content in Word

- Open Microsoft Word.
- Use the **DiscereNow Template Builder for Word**.
- Structure your content using predefined learning blocks.
- Save the file as `.docx`.

### 2. Import into DiscereNow Studio

- Open DiscereNow Studio.
- Upload your `.docx` file.
- The system will parse and display the course structure.

### 3. Configure course settings

Fill in:

- Course name
- Description
- Introduction
- Keywords
- Cover image
- SCORM settings, such as version and completion mode

### 4. Review the structure

- Navigate through chapters and lessons.
- Validate content blocks.
- Ensure formatting and hierarchy are correct.

### 5. Apply visual themes

- Customize styles globally or per block.
- Adjust the visual identity as needed.

### 6. Export the course

Choose one of the available options:

#### SCORM Package

Generates a SCORM 1.2 package ready for LMS upload.

#### Web Version

Generates a static site for hosting on platforms such as Vercel, Netlify, or any static server.

## Supported Learning Blocks

DiscereNow Studio supports structured content such as:

- Text and paragraphs
- Image + text combinations
- Accordions
- Tabs
- Cards and flip cards
- Buttons
- Callouts
- Videos
- Quizzes, currently in beta

## Notes

- Only structured `.docx` files are supported.
- Free-form Word documents may not work correctly.
- Some features are still evolving.

## Purpose

DiscereNow Studio is designed to simplify and accelerate the creation of digital learning experiences by leveraging a familiar tool, Microsoft Word, and converting it into scalable e-learning outputs.

<p align="right">
  <a href="#discerenow-studio">Back to top</a>
</p>

---

<a id="português-brasil"></a>

# DiscereNow Studio

## O que é o DiscereNow Studio?

O DiscereNow Studio é uma aplicação desktop desenvolvida para transformar documentos estruturados do Microsoft Word em cursos digitais completos.

Ele faz parte do ecossistema DiscereNow e atua como a camada de processamento de um fluxo **Word → SCORM/Web**, permitindo que designers instrucionais criem conteúdo no Word e convertam esse conteúdo em experiências interativas de aprendizagem.

A aplicação lê arquivos `.docx` estruturados com a metodologia DiscereNow, interpreta os blocos de aprendizagem e gera um curso completo que pode ser exportado como:

- Pacote SCORM 1.2 para plataformas LMS
- Aplicação web estática para hospedagem

## Instalação

1. Acesse a seção **Releases** deste repositório.
2. Baixe a versão mais recente (`.zip`).
3. Extraia o conteúdo do arquivo.
4. Execute o arquivo executável:
   - Windows: `DiscereNow Studio.exe`
   - macOS/Linux: build correspondente, quando disponível.

Nenhuma configuração adicional é necessária além de extrair e executar a aplicação.

## Requisito: Node.js (npm)

O DiscereNow Studio requer que o **Node.js** esteja instalado.

O Node.js inclui o **npm**, necessário para gerar exportações SCORM e Web.

Se o Node.js não estiver instalado, os recursos de exportação não funcionarão.

Baixe o Node.js aqui:  
https://nodejs.org/

Após a instalação, reinicie o sistema ou o terminal.

## Tutorial básico de uso

### 1. Prepare seu conteúdo no Word

- Abra o Microsoft Word.
- Use o **DiscereNow Template Builder for Word**.
- Estruture seu conteúdo usando os blocos de aprendizagem predefinidos.
- Salve o arquivo como `.docx`.

### 2. Importe no DiscereNow Studio

- Abra o DiscereNow Studio.
- Faça upload do arquivo `.docx`.
- O sistema irá interpretar e exibir a estrutura do curso.

### 3. Configure as informações do curso

Preencha:

- Nome do curso
- Descrição
- Introdução
- Palavras-chave
- Imagem de capa
- Configurações SCORM, como versão e modo de conclusão

### 4. Revise a estrutura

- Navegue pelos capítulos e lições.
- Valide os blocos de conteúdo.
- Verifique se a formatação e a hierarquia estão corretas.

### 5. Aplique temas visuais

- Personalize os estilos globalmente ou por bloco.
- Ajuste a identidade visual conforme necessário.

### 6. Exporte o curso

Escolha uma das opções disponíveis:

#### Pacote SCORM

Gera um pacote SCORM 1.2 pronto para envio a uma plataforma LMS.

#### Versão Web

Gera um site estático para hospedagem em plataformas como Vercel, Netlify ou qualquer servidor estático.

## Blocos de aprendizagem suportados

O DiscereNow Studio suporta conteúdos estruturados como:

- Textos e parágrafos
- Combinações de imagem + texto
- Accordions
- Abas
- Cards e flip cards
- Botões
- Callouts
- Vídeos
- Quizzes, atualmente em beta

## Observações

- Apenas arquivos `.docx` estruturados são suportados.
- Documentos livres do Word podem não funcionar corretamente.
- Algumas funcionalidades ainda estão em evolução.

## Propósito

O DiscereNow Studio foi desenvolvido para simplificar e acelerar a criação de experiências digitais de aprendizagem, aproveitando uma ferramenta familiar, o Microsoft Word, e convertendo seu conteúdo em saídas escaláveis de e-learning.

<p align="right">
  <a href="#discerenow-studio">Voltar ao topo</a>
</p>
