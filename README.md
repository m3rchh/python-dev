# 💻 Python Dev: Site de ChatBot com IA

Este projeto implementa um chatbot interativo utilizando a biblioteca **Streamlit** para interface web e a API da **OpenAI** como motor de inteligência artificial.
O objetivo é criar uma aplicação simples de chat em que o usuário envia mensagens e a IA responde, mantendo o histórico da conversa.

---

## 📌 Tecnologias utilizadas

- Python
- Streamlit → interface web.
- OpenAI API → modelo de IA.

---

## 🛠️ Instalação das dependências
Para rodar o projeto, instale no prompt de comando, as bibliotecas necessárias:
- pip install streamlit
- pip install openai

---

## 🔶 Funcionamento da aplicação 🔶
1- Usuário digita uma mensagem.

2- Mensagem é exibida no chat e salva no histórico.

3- A IA processa a entrada e gera uma resposta usando o modelo GPT-4o.

4- A resposta é exibida na tela e adicionada ao histórico.


---


## 💻 Estrutura do código

### 🔹 Configurando o modelo de IA:
modelo = OpenAI(api_key="")

---

### 🔹 Interface da página
- *st.write("### ChatBot com IA")* → título exibido na página.
- *st.chat_input* → campo de entrada para mensagens do usuário.
- *st.chat_message* → exibição das mensagens do usuário e da IA.

---

### 🔹 Gerenciamento de estado
- *st.session_state["lista_mensagens"]* → armazena todo o histórico da conversa.

Isso garante que, mesmo após novas interações, as mensagens anteriores continuem visíveis.

---

## ⚠️ Observações Importantes ⚠️

- É necessário possuir uma chave de API válida da OpenAI.
	- Portanto, preencha o campo vazio **""** em **OpenAI(api_key="")** com a sua chave API.
- O modelo utilizado é o **"gpt-4o"**, mas existem outros modelos que podem ser usados!
