# 📱 Criando um App Android com Suporte a Vários Idiomas

Este projeto foi desenvolvido como parte da **Formação Android da [Digital Innovation One (DIO)](https://www.dio.me/)**.  
O objetivo é criar um aplicativo Android simples, utilizando **Jetpack Compose**, com suporte à **internacionalização (i18n)** para que o texto exibido seja automaticamente adaptado de acordo com o idioma configurado no dispositivo.

---

## 🎯 Objetivos do Projeto
- Criar uma aplicação Android básica em **Kotlin** utilizando o **Android Studio**.
- Explorar os conceitos de:
  - **Activity** e ciclo de vida
  - **Internacionalização (i18n)** com `strings.xml`
- Implementar suporte a **múltiplos idiomas**.

Como utilizei o Android Studio versão 2025.1.2 aprofundei meus estudos nos conceitos:
  - **Jetpack Compose** para construção de interfaces modernas
  - **Scaffold**, **Box** e alinhamentos de layout

---

## 🛠️ Tecnologias Utilizadas
- [Kotlin](https://kotlinlang.org/)  
- [Android Studio (última versão)](https://developer.android.com/studio)  
- [Jetpack Compose](https://developer.android.com/jetpack/compose)  
- [Material 3](https://m3.material.io/)  

---

## 📂 Estrutura do Projeto

```
app/
|-- src/
|-- main/
|-- java/com/alinykelly/primeiroapp/
│ |-- MainActivity.kt
|-- res/
|-- values/strings/strings.xml # Strings em português (padrão)
|-- |-- strings.xml # Strings em inglês
```

---

## 🌍 Internacionalização (i18n)

O texto exibido no app é buscado através do arquivo de recursos `strings.xml`.  
Exemplo em português (**values/strings/strings.xml**):

```xml
<resources>
    <string name="app_name">Meu primeiro App</string>
    <string name="greeting">Olá %1$s! （￣︶￣）↗　</string>
</resources>
```

Exemplo em inglês (**values/strings/strings.xml (en)**):

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">My first App</string>
    <string name="greeting">Hello %1$s! （￣︶￣）↗　</string>
</resources>
```

O Android seleciona automaticamente o idioma correto de acordo com as configurações do dispositivo.

## 📸 Demonstração

- Inglês: Hello Android!

<img width="618" height="964" alt="image" src="https://github.com/user-attachments/assets/695cb910-ca77-4811-a991-0670d44dadff" />

- Português: Olá Android!

<img width="619" height="985" alt="image" src="https://github.com/user-attachments/assets/eebdf9a3-4d6a-421b-9085-ea8ca450b8a8" />

## 🚀 Como Executar o Projeto

1. Clone este repositório:
```git clone https://github.com/AlinyKelly/App-VariosIdiomas-Projeto-DIO.git```
2. Abra o projeto no Android Studio.
3. Execute o app em um emulador ou dispositivo físico.
4. Altere o idioma do dispositivo e veja o texto sendo atualizado automaticamente.

## 📚 Aprendizados

- Criação de uma aplicação Android com Jetpack Compose.
- Organização de recursos de strings para suportar múltiplos idiomas.
- Estruturação de layout com Scaffold e centralização de elementos com Box.
- Uso do Preview no Android Studio para visualizar a UI sem rodar no emulador.

## ✨ Autor

Projeto prático desenvolvido por Aliny Kelly durante a Formação Android da DIO.

