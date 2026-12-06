# CTF Vault — Base de Conhecimento Pessoal para CTF

Ferramenta **100% client-side** (um único arquivo HTML, sem servidor e sem dependências externas) para registrar técnicas, insights e padrões de reconhecimento aprendidos em CTFs, de um jeito que não se perde e que é fácil de buscar depois.

> Ela não resolve CTF por você. Serve para você não esquecer o que já aprendeu.

## Por que essa ferramenta existe

É comum(pelo menos para mim) aprender uma técnica nova durante um CTF, nunca mais anotar em lugar nenhum, e meses depois não lembrar como refazer aquilo ou como funcionava aquela técnica. Eu costumava guardar essas técnicas e insights em blocos de notas soltos ou pastas (como `ctf_xyz/readme.md`) mas é péssimo para buscar quando eu precisava daquilo de novo(ou nem lembrava que usei em algum momento.

O CTF Vault te permite organizar o conhecimento por **técnica/categoria**, com tags cruzadas e um modo de busca rápida para o que você precisa reconhecer na hora, em um CTF, Pentest ou no meio de uma prova.

## Como usar

1. Baixe o arquivo `ctf-vault.html`.
2. Abra em um navegador.
3. Clique em **+ Nova nota** e comece a registrar.

Não precisa de internet para funcionar (as fontes do Google Fonts são opcionais e só afetam a tipografia), os dados são persistidos via `localStorage` do navegador.

## Funcionalidades

| Recurso | O que faz |
| --- | --- |
| **Categorias** | Web, Pwn/Binário, Cripto, Privesc/Pós-exploração, Forense/Perícia, Rede/Infra, Outro — organiza por tipo de técnica, não por CTF |
| **Tags** | Palavras-chave livres que cruzam categorias (ex: uma nota pode ser `web` + `ssti` + `rce` ao mesmo tempo) |
| **Busca** | Full-text sobre título, contexto, indício, técnica, payload e referências de todas as notas |
| **Modo "⚡ atalhos"** | Filtra só as notas marcadas como gatilho de reconhecimento rápido — seu índice de triagem para usar durante a prova, sem reler a explicação inteira |
| **Template de nota** | Campos estruturados: Contexto, Indício (o que te faz suspeitar da próxima vez), Técnica/explicação, Payload/comando que funcionou, Referências e CTF de origem |
| **Exportar / Importar JSON** | Backup completo das notas, ou para levar os dados para outro navegador/computador |

## Estrutura de uma nota

Cada nota segue o mesmo template, pensado para separar **o que aconteceu** de **como reconhecer de novo**:

- **Contexto** — em que situação isso apareceu
- **Indício** — o sinal que indica essa técnica (o atalho mental para a próxima vez)
- **Técnica** — a explicação conceitual
- **Payload** — o comando/código exato que funcionou
- **Referências** — links e fontes
- **Tags** e **categoria** — para cruzar e filtrar depois

## Filosofia

- Organizar por **técnica** e não por evento — você faz a busca pela técnica quando precisar dela de novo, não pelo CTF onde a viu.
- Separe a **explicação profunda** do **atalho de reconhecimento rápido** — são usados em momentos diferentes (estudo vs. prova ao vivo).
- Registre o **porquê** você suspeitou daquilo, não só a técnica em si — é a parte que mais rápido se perde da memória.

## Privacidade

Todas as notas ficam salvas apenas no `localStorage` do navegador em que você abriu o arquivo. Nada é enviado para servidores. Use o **Exportar** periodicamente como backup — sem isso, limpar os dados do navegador apaga as notas.
## Licença

Uso livre, educacional e pessoal.
