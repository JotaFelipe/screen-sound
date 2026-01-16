# Screen Sound 🎶

## 📌 Objetivo
Este projeto tem como finalidade **praticar a modelagem de classes e relacionamentos utilizando o Spring Data JPA**.  
O foco principal é compreender e aplicar corretamente os conceitos de **entidades, relacionamentos e consultas** em um contexto realista.

---

## 🎼 Escopo do Projeto
- Modelagem da relação entre **Artista** e **Música**:
  - Um **Artista** pode estar associado a várias músicas.
  - Uma **Música** só pode ser salva no banco de dados se o **Artista** já estiver previamente cadastrado.
- Implementação de **Derived Queries** e **JPQL** para:
  - Verificar se um artista já está cadastrado.
  - Buscar músicas associadas a um determinado artista.

---

## 🛠️ Tecnologias Utilizadas
- **Java 17+**
- **Spring Boot 4.0.1**
- **Spring Data JPA**
- **Hibernate**
- **Banco de Dados Relacional (PostgreSQL)**
- **Maven**

---

## ⚙️ Funcionalidades
- Cadastro de artistas.
- Cadastro de músicas vinculadas a artistas já existentes.
- Consulta de músicas por artista.
- Validação para impedir o cadastro de músicas sem artista associado.

---

João Felipe | Ciência da Computação 
<br>
<br>
<a href="https://www.linkedin.com/in/jotafelpe/" target="_blank"><img loading="lazy" src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" target="_blank"></a>   

---

## 🚀 Como Executar
1. Clone este repositório:
   ```bash
   git clone git@github.com:JotaFelipe/screen-sound.git
