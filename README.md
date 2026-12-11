# Mercado Flex — UTFPR

![Java 25](https://img.shields.io/badge/Java-25-E76F00?logo=openjdk) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0.6-6DB33F?logo=springboot) ![React](https://img.shields.io/badge/React-19-149ECA?logo=react)

Projeto acadêmico de concepção e desenvolvimento de um fluxo de compras e checkout. O foco técnico é a modelagem de domínio e a integração entre camadas, com um protótipo de interface.

## Estrutura e decisões

| Camada | Implementação |
| --- | --- |
| Domínio | Carrinho, cliente, pedido, item e produto |
| Aplicação | Caso de uso FinalizarCompraUseCase |
| Integração | Contrato de gateway e adaptador InfinitePay Pix |
| Frontend | React, TypeScript, Vite; componentes e hook de checkout |
| Documentação | Artefatos de concepção, riscos e casos de uso |
| Testes | Testes do caso de uso de finalização |

A interface referencia `POST /api/checkout/finalizar/{clienteId}`. A existência do contrato e do adaptador não comprova que uma cobrança real esteja operacional; o repositório deve ser tratado como protótipo acadêmico.

## Explorar localmente

Backend (JDK 25):

```bash
cd backend
./mvnw test
./mvnw spring-boot:run
```

Frontend (Node compatível com Vite 8):

```bash
cd frontend
npm install
npm run dev
```

Execute em terminais separados, a partir da raiz. A inicialização e o fluxo integrado não foram revalidados nesta revisão; não utilize dados ou pagamentos reais.

[Backend](backend) · [Frontend](frontend) · [Documentação](docs) · [Testes](backend/src/test)

Projeto acadêmico da UTFPR.
