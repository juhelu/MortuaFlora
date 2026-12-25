<div align="center">

<img src="L0G.png" alt="Mortua Flora" width="130">

# Mortua Flora
### *Flores Mortais*

*Mortua* (Mortal) + *Flora* (Flores) | Latim

Falso Sistema de Vendas de Plantas Raras e uma Armadilha Contra o Consumismo.

[![Visitar o site](https://img.shields.io/badge/▶_VISITAR_O_SITE-2f5d3a?style=for-the-badge)](https://juhelu.github.io/MortuaFlora/)
&nbsp;
[![Previsões climáticas](https://img.shields.io/badge/☀_PREVISÕES_CLIMÁTICAS-7a1f3d?style=for-the-badge)](https://juhelu.github.io/MortuaFlora/PRE.html)

![HTML5](https://img.shields.io/badge/HTML5-111?logo=html5&logoColor=e34f26)
![CSS3](https://img.shields.io/badge/CSS3-111?logo=css3&logoColor=1572b6)
![JavaScript](https://img.shields.io/badge/JavaScript-111?logo=javascript&logoColor=f7df1e)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-111?logo=github&logoColor=white)
![LGPD](https://img.shields.io/badge/LGPD-conforme-2f5d3a)

</div>

---

## 🥀 A ideia

Dez plantas raras, escolhidas de propósito pela aparência única que as torna alvo do mercado de coleção. Muitas delas estão extintas na natureza ou vivem em regiões de difícil acesso, adaptadas a condições brutais de sobrevivência.
O site parece uma loja, mas **não vende nada**. O objetivo é conscientizar sobre o consumo de espécies raras e sobre a preservação ambiental. Para desbloquear as plantas, a pessoa precisa preencher um formulário com várias etapas, que filtra de propósito quem só quer chegar rápido ao preço e à informação para revenda.

> **Projeto Acadêmico (UNINOVE).** Nenhuma Venda Real é Realizada.

## 🧭 Arquitetura do Site

| Áreas |
|---|---|
| 🌿 **Plantas** | Catálogo com 10 Espécies. Os detalhes são "Liberados"" Após o Formulário. |
| 📖 **Guias** | Dois PDFs: *Guia para Iniciantes* e *Guia de Plantas Exóticas*, com Curiosidades, Origem, Clima e Glossário. |
| 🧰 **Ferramentas** | Itens Básicos de um Jardineiro, Mostrando que não é Preciso Muito. |
| ☀️ **Previsões** | Previsão de 7 Dias para Qualquer Cidade do Mundo, com Recomendação de Cultivo por Espécie. |
| 🏥 **Hospital** | Pronto-Socorro 24h para Plantas em Estado Crítico, com Link para o "Google Maps". |
| 💬 **Contato** | WhatsApp, Telefone, Instagram, E-mail e Aviso de Privacidade. |

## 🔄 Formulários

1. Usuário observa a planta ao tentar descobrir, aparece o botão **Consultar Disponibilidade**.
2. Preenche os Dados do Formulário. Cada Campo é Validado (Telefone, E-Mail e CEP).
3. Aceita o Aviso de Privacidade (LGPD). Dados com uso exclusivo comercial.
4. Dados Pessoais são **Criptografados no Navegador** e Gravados no Banco de Dados.
5. Equipe e a Usuário Recebem uma Cópia das Respostas com a Mensagem: *"Entraremos em Contato."*

## 🛡️ Segurança e Privacidade

- 🔐 **Criptografia de Ponta a Ponta no Navegador** (RSA-OAEP + AES-GCM, Web Crypto API)
- 🤖 **AntiRobô:** Campo-Armadilha (*HoneyPot*) | (Tempo Mínimo de Preenchimento e Limite de Envios por Navegador)
- 🧱 **Política de Segurança de Conteúdo (CSP)** + Bloqueio de Exibição Dentro de Outros Sites.
- ©️ **Autoria:** Marca d'Água e MetaDados nas Imagens e PDFs. Bloqueio de Arrastar + Salvar Imagens +Licença Proprietária.
- 📜 **LGPD:** Aviso de Privacidade com Responsável, Direitos, Base Legal e Prazo de Guarda.

<details>
<summary><b>⚙️ Detalhes Técnicos</b></summary>

<br>

| Camada | Tecnologia |
|---|---|
| Interface | HTML5, CSS3 Responsivo (Protótipo no Canva) |
| Lógica | JavaScript Puro, sem Frameworks |
| Banco de Dados | API REST/JSON NoSQL **Technoworks** (UNI9) |
| Clima | API **Open-Meteo** (Geocodificação e Previsão) |
| E-mail | EmailJS |
| Hospedagem | GitHub Pages |

**Decisões de Projeto**
- Sem Servidor Próprio | Roda no Navegador, Simplificando a Publicação e o Custo.
- Única Coleção no Banco, Separada por Tipo de Registro (Interesse, Pedido, Estoque).
- Arquivos com Nomes Curtos e Estrutura Plana.

**Limitações Conhecidas**
- Hospedagem Estática não Permite Limite por IP Nem Cabeçalhos de Segurança do Servidor.
- Imagens Públicas Podem ser Copiadas por Captura de Tela.
- A API Educacional é OpenSource. Cifrar os Dados e Manter Backups para Privacidade e Evitar Perdas.

</details>

## 👥 Créditos

- **Desenvolvimento, Logotipo e Identidade Visual:** Júlia.H.Ramos
- **Brainstorm e Conclusão:** Serena Astare (J.H.R)
- **Ferramentas:** Canva (Protótipo), Claude (Código), Open-Meteo e Technoworks (APIs)

Dados Meteorológicos por [Open-Meteo.com](https://open-meteo.com/).

## ⚖️ Licença

© 2026 Júlia.H.Ramos – Mortua Flora. Todos os direitos reservados. Visualização Permitida para Avaliação Acadêmica; Cópia, Reutilização e Treinamento de IA são Proibidos sem Autorização. Veja [LICENSE](LICENSE) e [SECURITY.md](SECURITY.md).

Contato: juheluani@uni9.edu.br

<details>
<summary>🇬🇧 <b>English summary</b></summary>

<br>

**Mortua Flora** ("mortal flowers") is an academic web project: a fake plant store designed as a trap against consumerism and a statement on conservation. Ten rare, endangered plants are unlocked through a multi-step form. Built with vanilla HTML/CSS/JavaScript on GitHub Pages, it integrates a REST/NoSQL API, client-side hybrid encryption (RSA-OAEP + AES-GCM), anti-bot controls, LGPD-compliant consent, an admin panel and a 7-day per-plant climate forecast (Open-Meteo). No real sales take place.

</details>
