<p align="center">
  <img src="assets/banner.png" alt="Guía Técnica de Despliegue y Aseguramiento de OpenEMR" width="100%" />
</p>

# 🏥 Manual de Instalación OpenEMR - Comunidad Hispana

![GitHub License](https://img.shields.io/badge/license-Open--Source-blue)
![Role](https://img.shields.io/badge/Role-Cybersecurity%20Engineer-red)

Este repositorio contiene una guía técnica detallada para la instalación y despliegue de **OpenEMR**, el sistema de gestión de historias clínicas electrónicas (EHR) de código abierto más popular del mundo. 

El objetivo de este manual es facilitar la adopción de herramientas digitales en clínicas y hospitales de habla hispana, garantizando una configuración robusta y eficiente.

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
Es una plataforma diseñada para la gestión de pacientes, citas, prescripciones electrónicas y generación de informes médicos. Es una herramienta valiosa por su flexibilidad y capacidad de personalización.

## 🛠️ Requisitos Previos
Para este manual se asume el uso de un sistema operativo basado en **Linux/Ubuntu**. Se recomienda el uso de **Visual Studio Code** como entorno de desarrollo debido a su facilidad de interacción.

---

## 🚀 Guía de Instalación

### 1. Instalar un Editor de Texto
Puedes instalar VS Code directamente desde la tienda de software de Ubuntu o mediante la terminal.

### 2. Instalar Git y Docker
Actualiza tu sistema e instala las herramientas de contenedorización:

```bash
# Instalar Git
$ sudo apt install git -y

# Configurar Git
$git config --global user.name "Tu Nombre"$ git config --global user.email "tu@email.com"

# Instalar Docker
$ sudo apt update
$ sudo apt install docker-ce
