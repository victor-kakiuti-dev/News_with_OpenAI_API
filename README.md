# 🧠 News_with_OpenAI_API

Este projeto utiliza **BeautifulSoup** e a **API da OpenAI** para criar uma aplicação que coleta, filtra e resume automaticamente **notícias sobre Inteligência Artificial (IA)** publicadas em sites.

---

## 🚀 Visão Geral

A aplicação foi criada com o objetivo de **automatizar a leitura e o resumo de conteúdos online**.  
Ela percorre sites de notícias, identifica quais links tratam de IA e gera **resumos curtos e diretos** sobre o que há de mais recente na área.

---

## ⚙️ Como Funciona

1. **Coleta de links**  
   Utiliza o `BeautifulSoup` para varrer o conteúdo HTML de um site e extrair todos os links relevantes.

2. **Filtragem com IA**  
   Os links coletados são enviados para a **API da OpenAI**, que analisa os títulos e descrições, filtrando apenas aqueles relacionados a **notícias de Inteligência Artificial**.

3. **Resumo das notícias**  
   O conteúdo de cada link selecionado é enviado novamente para a IA, que gera um **resumo objetivo** do texto, destacando as informações principais.

4. **(Opcional)**: Envio automático  
   Pode ser integrado com um bot (por exemplo, Telegram, Discord, etc.) para enviar um resumo diário das notícias de IA.

---

## 🧩 Tecnologias Utilizadas

- **Python 3**
- **BeautifulSoup4** – para web scraping  
- **Requests** – para fazer as requisições HTTP  
- **OpenAI API** – para filtragem e resumo dos conteúdos  
