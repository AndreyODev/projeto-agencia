# Projeto Agência

Landing page estática de uma agência digital fictícia ("Agência Fake"), feita com HTML e CSS como exercício de layout e responsividade. Existe uma versão alternativa do mesmo layout no repositório [`projeto-agencia-flexgrid`](https://github.com/AndreyODev/projeto-agencia-flexgrid).

## O que a página contém

- Barra de navegação com logo, menu (Home, Sobre Nós, Serviços) e botão "Fale Conosco"
- Seção de destaque "Agência Digital" com chamada "Contrate agora" e imagem
- Seção "O que podemos fazer pelo seu negócio": Desenvolvimento de Sites, Desenvolvimento de Apps e Marketing (com textos de preenchimento)
- Rodapé com botão de WhatsApp

Os links do menu são provisórios (apontam para `#`).

## Estrutura

```text
.
├── index.html
├── css/
│   ├── style.css            # Estilos principais (usa Flexbox)
│   └── responsividade.css   # Regras responsivas (@media)
└── img/                     # Imagens e ícones
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5 e CSS3.
