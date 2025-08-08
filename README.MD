# 🔐 Página de Login Responsiva

Uma página de login moderna e responsiva desenvolvida com HTML, CSS (Tailwind CSS) e JavaScript, otimizada para todos os dispositivos.

## 📱 Características

- **Design Responsivo**: Adapta-se perfeitamente a celulares, tablets e desktops
- **Interface Moderna**: Visual limpo com efeitos de sombra e bordas arredondadas
- **Ícones Elegantes**: Utiliza Lucide Icons para melhor experiência visual
- **Campos de Entrada**: Email e senha com placeholders centralizados
- **Funcionalidades**: Checkbox "Lembrar-me" e link "Esqueceu a senha?"
- **Call-to-Action**: Botão de login e link para registro

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica da página
- **Tailwind CSS 4**: Framework CSS para estilização responsiva
- **Lucide Icons**: Biblioteca de ícones moderna e leve
- **JavaScript**: Para inicialização dos ícones

## 📐 Responsividade

### Desktop (2XL)

- Formulário: 33% da largura da tela e 33% da altura
- Layout otimizado para telas grandes

### Desktop (XL)

- Formulário: 50% da largura da tela e 50% da altura
- Adaptação para telas médias

### Mobile/Tablet

- Formulário: 92% da largura da tela (w-11/12)
- Altura se ajusta automaticamente ao conteúdo

## 🎨 Design Features

- **Background**: Suporte a imagem de fundo (`background.jpg`)
- **Sombra Colorida**: Efeito de sombra rosa/magenta (`rgba(240, 46, 170, 0.7)`)
- **Bordas Arredondadas**: Design moderno com `rounded-xl`
- **Campos Circulares**: Inputs com `rounded-full`
- **Texto Centralizado**: Placeholders centralizados para melhor UX

## 📁 Estrutura de Arquivos

```
projeto/
│
├── index.html          # Página principal
├── background.jpg      # Imagem de fundo (opcional)
|── tailwind.config.js  # Configuração Tailwind simples
└── README.md          # Este arquivo
```

## 🚀 Como Usar

1. **Clone ou baixe** os arquivos do projeto
2. **Adicione uma imagem de fundo** (opcional):
   - Coloque sua imagem como `background.jpg` na raiz do projeto
   - Ou remova a classe `bg-[url('./background.jpg')]` do body
3. **Abra** o arquivo `index.html` em qualquer navegador moderno

## 🌐 CDN Dependencies

O projeto utiliza as seguintes dependências via CDN:

- **Tailwind CSS 4**: `https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4`
- **Lucide Icons**: `https://unpkg.com/lucide@latest/dist/umd/lucide.js`

> ⚠️ **Nota**: Uma conexão com a internet é necessária para carregar as dependências.

## 📱 Breakpoints Responsivos

| Dispositivo | Breakpoint | Largura do Form  | Altura do Form  |
| ----------- | ---------- | ---------------- | --------------- |
| Mobile      | < 1280px   | 91.67% (w-11/12) | Auto            |
| Desktop XL  | ≥ 1280px   | 50% (xl:w-1/2)   | 50% (xl:h-1/2)  |
| Desktop 2XL | ≥ 1536px   | 33% (2xl:w-1/3)  | 33% (2xl:h-1/3) |

## ✨ Funcionalidades

### Campos de Input

- **Email**: Validação HTML5 automática
- **Senha**: Campo protegido (type="password" deve ser corrigido no código)
- **Ícones**: User e Lock icons posicionados à direita dos campos

### Opções Adicionais

- **Remember Me**: Checkbox para manter login
- **Forgot Password**: Link para recuperação de senha
- **Register Link**: Redirecionamento para página de cadastro

## 📄 Licença

Este projeto está disponível para uso livre. Sinta-se à vontade para modificar e adaptar conforme suas necessidades.

**Desenvolvido com ❤️ usando Tailwind CSS e Lucide Icons**
