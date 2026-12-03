# SaaS

Protótipo React com a página inicial do Vite. Nesta versão ainda não há
fluxos de negócio nem servidor de aplicação.

Com Node.js 22.12+ (ou 20.19+), execute na raiz:

```sh
npm ci
npm run dev
```

Abra o endereço exibido no terminal. Antes de publicar, rode
`npm run lint` e `npm run build`; o resultado está em `dist/`.

Para hospedar em um subdiretório, passe a base no build (por exemplo,
`npm run build -- --base /saas/`). O HTML e os ícones do aplicativo
devem ser servidos sob esse mesmo caminho.
