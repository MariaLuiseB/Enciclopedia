# README.md

## 📘 Enciclopédia HTML e Conceitos CSS

Este projeto consiste em uma página `index.html` com exemplos e explicações de elementos HTML fundamentais e conceitos básicos de CSS, servindo como material de estudo e referência rápida para desenvolvimento web.

---

# 📂 Estrutura do Projeto

```bash
/
└── index.html
└── README.md
/css
└── style.css
```

---

# 🚀 Objetivo

A página apresenta:

* Principais elementos HTML
* Atributos importantes
* Exemplos práticos de uso
* Conceitos fundamentais de CSS
* Explicações sobre herança e cascata

Ideal para iniciantes em desenvolvimento front-end.

---

# 🧱 Elementos HTML Abordados

## 🔗 `<a>`

Cria hyperlinks para:

* Sites externos
* Páginas internas
* E-mails
* Telefones
* Fragmentos da página

### Exemplo

```html
<p>
  Este é um parágrafo com um
  <a href="https://www.google.com">link para o Google</a>.
</p>
```

### Principais atributos

| Atributo | Função                   |
| -------- | ------------------------ |
| `href`   | URL de destino           |
| `target` | Define onde abrir o link |

---

## 💬 `<blockquote>`

Representa uma citação extensa.

### Exemplo

```html
<blockquote cite="https://www.huxley.net/bnw/four.html">
  <p>
    Words can be like X-rays...
  </p>
</blockquote>
```

### Principais atributos

| Atributo | Função           |
| -------- | ---------------- |
| `cite`   | Fonte da citação |

---

## 📝 `<p>`

Representa um parágrafo de texto.

### Exemplo

```html
<p>Este é um parágrafo.</p>
```

### Principais atributos

| Atributo | Função              |
| -------- | ------------------- |
| `style`  | Estilo inline       |
| `id`     | Identificador único |
| `class`  | Classe CSS          |

---

## 🖼️ `<img>`

Insere imagens no documento HTML.

### Exemplo

```html
<img
  src="paisagem.jpg"
  alt="Montanhas ao amanhecer"
  width="600"
  height="400"
>
```

### Principais atributos

| Atributo | Função            |
| -------- | ----------------- |
| `src`    | Caminho da imagem |
| `alt`    | Texto alternativo |
| `width`  | Largura           |
| `height` | Altura            |

---

## 📋 `<ul>` e `<li>`

Criam listas não ordenadas.

### Exemplo

```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```

---

## 🔘 `<button>`

Cria botões interativos.

### Exemplo

```html
<button type="submit">Enviar</button>
```

### Principais atributos

| Atributo   | Função             |
| ---------- | ------------------ |
| `type`     | Tipo do botão      |
| `disabled` | Desabilita o botão |
| `value`    | Valor enviado      |

---

## 📨 `<form>`

Representa formulários HTML.

### Exemplo

```html
<form action="/submit" method="post">
  <input type="text" name="nome">
  <button type="submit">Enviar</button>
</form>
```

### Principais atributos

| Atributo  | Função       |
| --------- | ------------ |
| `action`  | URL de envio |
| `method`  | Método HTTP  |
| `enctype` | Codificação  |

---

## ⌨️ `<input>`

Campo de entrada de dados.

### Exemplo

```html
<input
  type="email"
  name="email"
  placeholder="seu@exemplo.com"
  required
>
```

### Principais atributos

| Atributo      | Função            |
| ------------- | ----------------- |
| `type`        | Tipo do campo     |
| `name`        | Nome do campo     |
| `placeholder` | Texto auxiliar    |
| `required`    | Campo obrigatório |

---

## 📚 `<section>`

Agrupa conteúdos relacionados.

### Exemplo

```html
<section id="sobre">
  <h3>Sobre Nós</h3>
  <p>Texto descritivo...</p>
</section>
```

---

# 🎨 Conceitos CSS

## 🔄 Herança CSS

Herança é o mecanismo onde propriedades CSS do elemento pai são transmitidas aos elementos filhos.

### Exemplo

```css
p {
  color: green;
}
```

```html
<p>
  Este é um parágrafo
  <em>enfatizado</em>
  dentro dele.
</p>
```

O elemento `<em>` herdará a cor verde.

---

## ✅ Propriedades Herdadas

Exemplos:

* `color`
* `font-family`
* `text-align`

---

## ❌ Propriedades Não Herdadas

Exemplos:

* `margin`
* `padding`
* `border`

### Exemplo

```css
p {
  border: medium solid;
}
```

O elemento filho não herdará a borda.

---

# ⚠️ Uso do `!important`

A diretiva `!important` aumenta a prioridade de uma declaração CSS.

### Exemplo

```css
p {
  color: red !important;
}
```

Mesmo que outra regra tente alterar a cor, o parágrafo continuará vermelho.

> O uso excessivo de `!important` não é recomendado.

---

# ▶️ Como Executar

1. Baixe ou clone o projeto
2. Abra o arquivo `index.html` no navegador

Ou utilize uma extensão como:

* Live Server (VS Code)

---

# 🛠️ Tecnologias Utilizadas

* HTML5
* CSS3

---

# 📖 Finalidade Educacional

Este material foi criado para estudo de:

* Estrutura HTML
* Semântica
* Formulários
* Links
* CSS básico
* Cascata e herança

---

# 👨‍💻 Autor

Projeto desenvolvido para fins de aprendizado e prática em desenvolvimento web.
