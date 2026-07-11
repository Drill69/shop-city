# Shop City

**Versão atualizada para entrega no GitHub — 11/07/2026**

Projeto front-end de uma plataforma que conecta clientes a supermercados e estabelecimentos locais de Nova Itarana. O repositório foi reorganizado para facilitar o acompanhamento do professor, a colaboração da equipe e a manutenção do código.

## Integrantes

- Kauã Oliveira
- José Davi Lima Almeida
- Marcos Carvalho Neris

> Confirme os nomes e acrescente outros integrantes do grupo antes da entrega, caso necessário.

## Professor colaborador

Adicionar como colaborador no GitHub: **VinicioCouto**.

Perfil: `https://github.com/VinicioCouto`


## Conformidade com os requisitos do professor

- Código-fonte completo do front-end incluído.
- Todos os arquivos HTML estão em `html/`.
- Todos os arquivos CSS estão em `css/`.
- Todos os arquivos JavaScript estão em `js/`.
- Todas as imagens e ilustrações estão em `img/`.
- O arquivo `README.md` está na raiz do projeto.
- HTML, CSS e JavaScript permanecem separados.
- O projeto pode ser executado pelo Live Server ou por servidor local.
- A navegação entre as páginas foi revisada.
- O mapa mantém o mercado selecionado e troca a seleção somente quando outro marcador é acionado.
- O layout é responsivo para celular, tablet, notebook e computador.

> A inclusão dos integrantes e do professor como colaboradores deve ser feita diretamente no GitHub, pois essa permissão não pode ser configurada dentro dos arquivos do projeto.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript puro
- LocalStorage para persistência do protótipo
- QRCode.js para geração local de QR Code PIX

## Estrutura do projeto

```text
projeto/
├── html/        # Todas as páginas HTML
├── css/         # Estilos globais e específicos de cada página
├── js/          # Regras, comportamentos e bibliotecas JavaScript
├── img/         # Imagens, ilustrações e ícones do projeto
└── README.md
```

A página inicial do sistema está em `html/index.html`.

## Principais páginas

- `html/index.html`: login
- `html/cadastro.html`: escolha do tipo de conta
- `html/cadastro-cliente.html`: cadastro do cliente
- `html/cadastro-comerciante.html`: cadastro do comerciante
- `html/confirmar-codigo.html`: confirmação do código
- `html/inicio.html`: página inicial do cliente
- `html/supermercado.html`: produtos do estabelecimento
- `html/mapa.html`: mapa interativo
- `html/carrinho.html`: carrinho de compras
- `html/finalizar-compra.html`: finalização por PIX ou dinheiro
- `html/entregas.html`: acompanhamento da entrega
- `html/perfil.html`: perfil do usuário
- `html/administrativo.html`: painel do comerciante

## Funcionalidades desenvolvidas

- Cadastro de clientes e comerciantes
- Validação e confirmação do cadastro por código no modo de demonstração
- Login por e-mail e senha
- Carregamento dos dados do usuário autenticado
- Busca de mercados e produtos
- Favoritos
- Mapa interativo com seleção persistente de marcadores e troca automática entre estabelecimentos
- Carrinho de compras
- Pagamento por PIX ou dinheiro
- Acompanhamento de pedidos e entregas
- Notificações consolidadas por pedido
- Perfil, edição de dados, pedidos e formas de pagamento
- Painel administrativo do comerciante
- Layout responsivo para celular, tablet, notebook e computador

## Como executar

### Opção 1 — extensão Live Server

1. Abra a pasta do projeto no Visual Studio Code.
2. Instale a extensão **Live Server**.
3. Abra `html/index.html`.
4. Clique em **Open with Live Server**.

### Opção 2 — servidor local com Python

Na pasta `projeto`, execute:

```bash
python -m http.server 8000
```

Depois abra no navegador:

```text
http://localhost:8000/html/index.html
```

## Contas de demonstração

### Cliente

- E-mail: `cliente@shopcity.com`
- Senha: `Shop1234`

### Comerciante

- E-mail: `central@shopcity.com`
- Senha: `Shop1234`

## Observações técnicas

Este projeto é um protótipo front-end. Os dados ficam armazenados no navegador por meio de `localStorage`. Envio real de e-mail, banco de dados remoto, autenticação segura, confirmação bancária de PIX, notificações push e GPS em tempo real exigem backend e serviços externos.

## Colaboradores no GitHub

Antes da entrega:

1. Abra o repositório no GitHub.
2. Acesse **Settings → Collaborators**.
3. Adicione todos os integrantes do grupo.
4. Adicione o usuário **VinicioCouto**.
5. Confirme que os convites foram enviados e aceitos.

## Sugestão de commits

Use mensagens claras, por exemplo:

```text
Cria estrutura inicial do projeto
Adiciona fluxo de cadastro e login
Implementa mapa interativo
Adiciona carrinho e pagamentos
Cria área de perfil
Corrige navegação e favoritos
Organiza pastas para entrega
Corrige seleção persistente dos mercados no mapa
```

## Checklist para o Google Classroom

- [ ] Link do repositório GitHub
- [ ] Nome de todos os integrantes
- [ ] Todos os integrantes adicionados como colaboradores
- [ ] Professor `VinicioCouto` adicionado como colaborador
- [ ] Código extraído e visível no repositório, sem enviar somente o ZIP
- [ ] `README.md` revisado
- [ ] Páginas testadas pelo Live Server
