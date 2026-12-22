# Quiz Multiplayer de Anime — pacote de 4 arquivos

Esta versão foi preparada para envio pelo GitHub no celular: **não precisa enviar as pastas `data/` nem `public/`**. O conteúdo dessas pastas já está incorporado dentro de `server.js`.

## Arquivos que devem ficar na raiz do repositório

- `server.js`
- `package.json`
- `render.yaml`
- `README.md`

## Publicar no Render

1. Crie um repositório no GitHub.
2. Envie os quatro arquivos acima para a raiz do repositório.
3. No Render, escolha **New → Blueprint** e conecte esse repositório.
4. Se o Render solicitar, defina `ADMIN_PASSWORD` e `DEMO_PASSWORD` como variáveis secretas.
5. Aguarde a publicação e abra o endereço `onrender.com` gerado.

## Acesso de demonstração

- Usuário: `Jose`
- Senha: `Jose1234` (ou o valor definido em `DEMO_PASSWORD`)
- Senha VIP padrão: `VIP2026` (recomenda-se definir `ADMIN_PASSWORD` no Render)

## Observações

- As salas e partidas ficam na memória do servidor; reiniciar o serviço apaga as salas ativas.
- O plano gratuito do Render pode suspender o serviço após um período sem uso, causando demora na primeira abertura.
- Este projeto é uma demonstração/protótipo, não um sistema de produção com banco de dados persistente.
