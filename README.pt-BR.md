<div align="center">

<!-- Coloque seu logo em docs/logo.png e descomente a linha abaixo
<img src="docs/logo.png" width="120" alt="Logo do Spectra Cursor">
-->

# ✨ Spectra Cursor

**O gerenciador e editor de cursores moderno para o Windows 11.**
Troque todas as setas do mouse com um clique, com packs animados em alta resolução, rastros, efeitos de clique e sons.

![Plataforma](https://img.shields.io/badge/plataforma-Windows%2011%20(64--bit)-0078D4?logo=windows&logoColor=white)
![Feito com](https://img.shields.io/badge/feito%20com-Rust-DEA584?logo=rust&logoColor=white)
![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-8B7CF6)
![Idiomas](https://img.shields.io/badge/idiomas-PT--BR%20%7C%20EN-3DDC97)
![Licença](https://img.shields.io/badge/licen%C3%A7a-Todos%20os%20direitos%20reservados-lightgrey)

[🇺🇸 English](README.md) · **🇧🇷 Português (BR)**

</div>

---

<!-- Adicione prints em docs/screenshots e descomente
<p align="center">
  <img src="docs/screenshots/packs.png" width="800" alt="Aba Packs">
</p>
-->

## 🌟 O que é o Spectra Cursor?

O Spectra Cursor é um app desktop nativo e rápido que deixa a personalização do ponteiro do Windows um prazer. Pense no clássico **CursorFX** da Stardock, refeito do zero em **Rust**, com uma interface escura e limpa, bem mais leve e com vários recursos extras.

Escolha um pack, clique em **Aplicar** e os **17 estados do ponteiro do Windows** (seleção normal, ocupado, texto, redimensionar, link e outros) mudam de uma vez. Sem mexer no registro e sem configurar seta por seta.

---

## 🎨 Packs animados em alta resolução

- **53 packs prontos já vêm dentro do app**, todos animados: Neon, Cyberpunk, Steampunk, Ceifador, Chama, Cometa, Gelo Ártico e muito mais.
- Os packs são gerados em **alta resolução, até 256 × 256 px** (o máximo que o sistema de cursores do Windows aceita), com quadros `.ani` totalmente animados e fluidos.
- Cada pack cobre **as 17 funções do ponteiro**: seleção normal, ajuda, trabalhando em segundo plano, ocupado, precisão, texto, escrita à mão, indisponível, 4 direções de redimensionar, mover, seleção alternativa, link, local e pessoa.
- Os cartões mostram uma prévia ao vivo, uma etiqueta de estilo (Neon, Escuro, Pastel, Frio, Quente…) e animam ao passar o mouse.
- Um pack que você apagou não volta sozinho, e um botão reinstala os incluídos quando você quiser.

---

## 🚀 Recursos

### 📦 Packs
- **Importe quase tudo:** packs `.zip` (com `.cur` / `.ani` / `.reg` / `.inf`), **pastas com vários packs**, **`.CurXPTheme`** e arquivos **`.CursorFX`** nativos (lidos direto, sem conversor externo).
- **Arrastar e soltar** arquivos ou pastas direto na janela.
- **Importação inteligente:** só adiciona o que ainda não está na biblioteca, sem duplicatas.
- **Nomes organizados:** os nomes dos packs são formatados automaticamente (`ceifador-sombrio` vira *Ceifador Sombrio*), no app e nos backups.
- 🔎 **Busca instantânea** por nome ou estilo, sem diferenciar acentos nem maiúsculas ("lamina" acha "Lâmina").
- ⭐ **Favoritos** e ordenação por *Nome, Estilo, Recém adicionados, Mais antigos, Modificados* e *Favoritos*.
- **Prévias grandes e centralizadas** de cada seta do pack, animadas em loop.

### ✏️ Editor
- **Troque qualquer seta** por uma imagem PNG, ICO ou BMP (convertida para `.cur` automaticamente).
- **Editor de ponto ativo:** escolha exatamente onde o clique acontece.
- **Velocidade da animação** dos cursores `.ani`, sem recodificar as imagens.
- **Salvar como novo pack:** editou um pack incluso? Salve a sua versão com outro nome e o original continua intacto. Ou use **Descartar alterações** para voltar ao que era.
- **Aba Manual:** monte o seu próprio pack escolhendo cada uma das 17 funções e salve na biblioteca.

### 🎛️ Ajustes (sempre sem destruir o original)
- **Tamanho até o máximo que o Windows permite** (os cursores são limitados a 256 × 256 px, contando sombra e brilho). O app calcula esse limite para cada pack e mostra para você.
- **Sombra projetada:** deslocamento, desfoque, opacidade e cor.
- **Brilho (glow) / halo:** raio, intensidade e cor.
- Controles de **matiz, saturação e brilho**.
- **Ao vivo no mouse de verdade:** cada mudança vale no ponteiro real enquanto você mexe nos controles. Os ajustes sempre partem do pack original, então dá para refazer à vontade.

### 💫 Efeitos (overlay)
- **22 estilos de rastro**, até **2 ao mesmo tempo**: Simples, Arco‑íris, Cometa, Fogo, Neon, Hélice, Laser, Gradiente, Fumaça, Relâmpago, Faíscas, Estrelas, Bolhas, Pixels, Eco, Fantasma, Teia, Onda, Pétalas, Órbita, Gelo e Corda.
- **12 efeitos de clique**, configuráveis **por botão do mouse** (esquerdo e direito, até 2 em cada): Ondulação, Onda de choque, Flash, Explosão, Buraco negro, Golpe, Rachadura, Gota, Fogos de artifício, Radar, Carimbo e Carga.
- **Aura** pulsante, partículas e arcos elétricos ao redor do cursor.
- Ajuste fino de duração, espessura, cor e opacidade dos rastros.
- **Temas de efeitos prontos** para ativar com um clique.

### 🔊 Sons de clique
- **14 sons prontos**, ou os seus próprios arquivos **`.wav`, `.mp3` e `.mid`**.
- Som separado para o botão esquerdo e o direito, com controle de volume.
- **Modo automático:** o som acompanha o efeito de clique escolhido.

### 💾 Backup e restauração
- Salve **todos os seus packs, os cursores da aba Manual e as configurações** em um único `.zip`.
- Vai formatar o PC? Instale o app, arraste o `.zip` para a janela e tudo volta, **inclusive o cursor ativo**.

### ⚙️ Integração com o sistema
- Fica na **bandeja do sistema**, com opção de minimizar para a bandeja ao fechar.
- **Troca rápida pela bandeja:** clique com o botão direito no ícone para aplicar um dos seus packs favoritos, ou escolha na lista completa, mesmo com a janela fechada. O clique esquerdo abre o app.
- **Iniciar com o Windows**, em silêncio na bandeja.
- **Instância única:** abrir de novo só traz a janela que já existe para a frente.
- Um clique para **restaurar os cursores padrão do Windows**.
- **Diagnóstico do tamanho do ponteiro**, para entender por que um cursor não aumenta.
- 🌍 **Idioma automático:** português em sistemas lusófonos, inglês nos demais.

### 🔒 Privado por natureza
Tudo roda localmente. Seus cursores são apenas lidos, convertidos e aplicados no seu próprio PC, e **nada é enviado para nenhum servidor**.

---

## 📥 Instalação

1. Abra a página de [**Releases**](../../releases).
2. Baixe o **`SpectraCursor_Setup_1.0.0.exe`**.
3. Execute o instalador (ele cria os atalhos na Área de Trabalho e no Menu Iniciar). É um pacote único e completo de cerca de 458 MB, porque já inclui os 53 packs em alta resolução.
4. Abra o **Spectra Cursor**, escolha um pack e clique em **Aplicar este pack**.

**Requisitos:** Windows 11 (64 bits).

---

## 🧭 Tour rápido

| Aba | Para que serve |
| --- | --- |
| **Packs** | Navegar, importar, favoritar, editar e aplicar packs de cursores |
| **Manual** | Montar um conjunto próprio escolhendo cada seta |
| **Ajustes** | Tamanho, sombra, brilho, matiz, saturação e luminosidade |
| **Efeitos** | Rastros, efeitos de clique, aura e partículas |
| **Sons** | Sons de clique para cada botão do mouse |
| **Geral** | Bandeja, iniciar com o Windows, backup e diagnóstico |
| **Sobre** | Créditos, licenças e apoio |

---

## ❤️ Apoie o projeto

Se o Spectra Cursor deixou o seu desktop mais bonito, considere apoiar o desenvolvimento:

- **Pix:** https://livepix.gg/sergiotech
- **PayPal:** `spectra.sergiotech@gmail.com`

Obrigado! ☕

---

## 📄 Licença

Copyright © 2026 **Sergio Crivelin (Sergio Tech)**. Todos os direitos reservados.

O Spectra Cursor é um **software de código fechado**, distribuído apenas como instalador pronto para usar. Os cursores e temas que você importa, edita ou cria continuam sendo de seus respectivos autores. Os componentes de código aberto usados no app estão creditados na tela **Sobre**.

A leitura dos formatos `.CursorFX` / `.CurXPTheme` foi implementada de forma independente, com referência ao projeto [Metamorphosis](https://github.com/SystemRage/Metamorphosis). Nenhum código dele é distribuído.

---

<div align="center">

Feito com 💜 por **Sergio Tech**

</div>
