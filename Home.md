# Projeto de Microserviços - 

Este projeto demonstra uma arquitetura de microserviços com três serviços principais: `microservicelogin`, `microservicenotificacao`, e `microserviceotimizar`. Cada serviço é construído e executado em contêineres Docker para facilitar a implantação e a escalabilidade. Este guia fornece as instruções para configurar e testar o projeto em um ambiente de sala de aula.

## Pré-requisitos

- **Docker**: Para criar e gerenciar os contêineres.
- **Docker Compose**: Para orquestrar múltiplos contêineres.

## Instruções de Uso

### Passo 1: Construir e Executar os Contêineres

1. **Construir as Imagens Docker**: No diretório raiz do projeto, execute o seguinte comando para construir as imagens dos serviços:
   ```bash
   docker-compose build
   ```

2. **Iniciar os Contêineres**: Depois de construir as imagens, inicie os contêineres com:
   ```bash
   docker-compose up
   ```

   Isso iniciará todos os microserviços e permitirá que eles se comuniquem entre si.

### Passo 2: Testar o Microserviço de Login

Após iniciar os contêineres com sucesso, você pode testar o funcionamento do microserviço de login enviando uma requisição `POST` usando `curl`. Este comando envia um conjunto de pedidos com informações detalhadas dos produtos para o endpoint do serviço de login.

#### Enviando a Requisição de Teste com `curl`

Para testar o endpoint `/api/Pedido/processar-pedidos`, execute o comando abaixo no terminal:

```bash
curl -X 'POST' \
  'http://localhost:5226/api/Pedido/processar-pedidos' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
    "pedidos": [
      {
        "pedidoId": 1,
        "produtos": [
          {"produtoId": "PS5", "dimensoes": {"altura": 40, "largura": 10, "comprimento": 25}},
          {"produtoId": "Volante", "dimensoes": {"altura": 40, "largura": 30, "comprimento": 30}}
        ]
      },
      {
        "pedidoId": 2,
        "produtos": [
          {"produtoId": "Joystick", "dimensoes": {"altura": 15, "largura": 20, "comprimento": 10}},
          {"produtoId": "Fifa 24", "dimensoes": {"altura": 10, "largura": 30, "comprimento": 10}},
          {"produtoId": "Call of Duty", "dimensoes": {"altura": 30, "largura": 15, "comprimento": 10}}
        ]
      }
      // (continua com os demais pedidos conforme necessário)
    ]
  }'
```

#### Explicação do Comando

- **`-X 'POST'`**: Especifica que estamos enviando uma requisição `POST` ao servidor.
- **URL (`http://localhost:5226/api/Pedido/processar-pedidos`)**: Este é o endpoint do microserviço de login onde a requisição será enviada.
- **`-H 'accept: */*'` e `-H 'Content-Type: application/json'`**: Define os cabeçalhos de aceitação e o tipo de conteúdo como JSON.
- **`-d`**: Especifica os dados enviados no corpo da requisição. Neste caso, estamos enviando uma lista de pedidos, cada um com um `pedidoId` e produtos associados, incluindo suas dimensões.

Esse teste permite simular o envio de uma carga de pedidos ao microserviço de login, verificando o fluxo de dados e o comportamento do serviço.

