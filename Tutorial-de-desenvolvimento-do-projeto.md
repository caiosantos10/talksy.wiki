# **Curso Prático: Criando seu App de Estudos de Inglês no iOS (SwiftUI) – Passo a Passo Modular**

---

## **Módulo 1 – Instalando o Ambiente e Rodando seu Primeiro App**

### **Objetivo**

Aprender a instalar o Xcode, criar um projeto e rodar o app no simulador (ou iPhone).

---

### **Passo 1: Instale o Xcode**

* **Só roda no Mac!**
* Baixe na [[App Store](https://apps.apple.com/br/app/xcode/id497799835?mt=12)](https://apps.apple.com/br/app/xcode/id497799835?mt=12).
* Abra o Xcode. Ele pode pedir para instalar componentes extras, aceite tudo.

---

### **Passo 2: Crie seu Projeto**

1. **Abra o Xcode** > `Create a new Xcode project`.
2. Selecione **App** > Next.
3. Preencha:

   * Product Name: `Talksy`
   * Interface: `SwiftUI`
   * Language: `Swift`
   * Desmarque “Include Tests” por enquanto.
   * Next > escolha onde salvar > Create.

---

### **Passo 3: Execute no Simulador**

* Com o projeto aberto, clique no botão **Run ▶️** no topo.
* Selecione um iPhone qualquer como simulador.
* O app deve abrir com uma tela branca ou escrito “Hello, world!”.

---

### **O que aconteceu aqui?**

* **Xcode** é a IDE que organiza seu projeto (arquivos, assets, configurações).
* **Swift** é a linguagem.
* **SwiftUI** é o framework para desenhar as telas (parecido com React no web).
* O projeto já vem com um arquivo `ContentView.swift` – esse é o ponto de partida da UI.
* O `App.swift` é o ponto de entrada do app (tipo o `main.ts` do Angular).

---
