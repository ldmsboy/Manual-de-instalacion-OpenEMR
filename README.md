# 🏥 Manual de Instalación OpenEMR - Comunidad Hispana

![GitHub License](https://img.shields.io/badge/license-Open--Source-blue)
![Role](https://img.shields.io/badge/Role-Cybersecurity%20Engineer-red)

[cite_start]Este repositorio contiene una guía técnica detallada para la instalación y despliegue de **OpenEMR**, el sistema de gestión de historias clínicas electrónicas (EHR) de código abierto más popular del mundo[cite: 7, 139]. 

[cite_start]El objetivo de este manual es facilitar la adopción de herramientas digitales en clínicas y hospitales de habla hispana, garantizando una configuración robusta y eficiente[cite: 9, 13].

---

## 📋 Tabla de Contenidos
* [¿Qué es OpenEMR?](#-qué-es-openemr)
* [Requisitos Previos](#-requisitos-previos)
* [Guía de Instalación](#-guía-de-instalación)
    1. [Editor de Texto](#1-instalar-un-editor-de-texto)
    2. [Git y Docker](#2-instalar-git-y-docker)
    3. [Configuración de Repositorio](#3-crear-un-repositorio-de-github)
    4. [Clonación Local (SSH)](#4-clonar-el-repositorio-localmente)
    5. [OpenEMR-CMD](#5-instalar-openemr-cmd)
* [Sobre el Autor](#-sobre-el-autor)

---

## 🩺 ¿Qué es OpenEMR?
[cite_start]Es una plataforma diseñada para la gestión de pacientes, citas, prescripciones electrónicas y generación de informes médicos[cite: 8]. [cite_start]Es una herramienta valiosa por su flexibilidad y capacidad de personalización[cite: 9].

## 🛠️ Requisitos Previos
[cite_start]Para este manual se asume el uso de un sistema operativo basado en **Linux/Ubuntu**[cite: 40]. [cite_start]Se recomienda el uso de **Visual Studio Code** como entorno de desarrollo debido a su facilidad de interacción[cite: 22].

---

## 🚀 Guía de Instalación

### 1. Instalar un Editor de Texto
[cite_start]Puedes instalar VS Code directamente desde la tienda de software de Ubuntu o mediante la terminal[cite: 23].

### 2. Instalar Git y Docker
Actualiza tu sistema e instala las herramientas de contenedorización:

```bash
# [cite_start]Instalar Git [cite: 41]
$ sudo apt install git -y

# [cite_start]Configurar Git [cite: 44, 45]
$git config --global user.name "Tu Nombre"$ git config --global user.email "tu@email.com"

# [cite_start]Instalar Docker [cite: 52, 62]
$ sudo apt update
$ sudo apt install docker-ce
