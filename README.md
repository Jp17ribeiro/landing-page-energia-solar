# Nome da sua empresa - Landing Page de Energia Solar

Uma landing page moderna e responsiva para apresentar soluções de energia solar, desenvolvida com HTML5, CSS3 e JavaScript vanilla.

## 🌟 Características

✅ **Design Moderno** - Interface limpa e profissional com gradientes e animações suaves  
✅ **Responsivo** - Funciona perfeitamente em desktop, tablet e mobile  
✅ **Otimizado para SEO** - Meta tags e estrutura semântica  
✅ **Sem dependências externas** - Apenas HTML, CSS e JavaScript  
✅ **Integração WhatsApp** - Formulário conectado ao WhatsApp Business  
✅ **Acessibilidade** - Navegação otimizada e contraste adequado  

## 📱 Seções

- **Navbar** - Navegação fixa com menu responsivo
- **Hero** - Seção de destaque com call-to-action
- **Benefícios** - 3 cards destacando vantagens da energia solar
- **Valores** - Visão, Missão e Lema da empresa
- **Serviços** - Grid de 4 serviços principais
- **Soluções** - Apresentação de soluções com imagem
- **Orçamento** - Formulário integrado ao WhatsApp
- **Footer** - Rodapé com informações

## 🚀 Como Usar

1. Clone o repositório:
```bash
git clone https://github.com/Jp17ribeiro/landing-page-energia-solar.git
cd landing-page-energia-solar
```

2. Abra o arquivo `index.html` no navegador ou use um servidor local:
```bash
# Com Python 3
python -m http.server 8000

# Com Python 2
python -m SimpleHTTPServer 8000

# Com Node.js (http-server)
npx http-server
```

3. Personalize o conteúdo:
   - Troque "Nome da sua empresa" pelo seu nome real
   - Atualize o número do WhatsApp no arquivo `index.html`
   - Substitua as imagens (imagem placa solar.jpg, etc)

## 📁 Estrutura de Arquivos

```
landing-page-energia-solar/
├── index.html
├── style.css
├── .gitignore
└── README.md
```

## 🎨 Paleta de Cores

- **Verde Primário**: #1df700
- **Verde Secundário**: #4CAF50
- **Verde Destaque**: #7ED321
- **Fundo Escuro**: #1b1f3b
- **Fundo Claro**: #f9fafb

## 🔧 Customização

### Mudar Número do WhatsApp
Abra `index.html` e encontre a linha:
```javascript
const numeroWhatsApp = '5524981102792';
```

### Mudar Cores
Edite as variáveis CSS em `style.css`:
```css
:root {
    --primary-color: #1df700;
    --secondary-color: #4CAF50;
    ...
}
```

## 📸 Imagens Necessárias

As seguintes imagens devem ser adicionadas na pasta raiz:
- `imagem placa solar.jpg` - Imagem hero principal
- `imagem solar eolica.jpg` - Seção valores
- `instalacao_paineis.jpg` - Serviço instalação
- `desenvolvimento_projetos.jpg` - Serviço desenvolvimento
- `mercado_livre.jpg` - Serviço mercado livre
- `manutencao_paineis.jpg` - Serviço manutenção
- `imagem mercado livre.jpg` - Seção soluções

## 🌐 Deploy

### No Vercel

1. Acesse [vercel.com](https://vercel.com)
2. Clique em "New Project"
3. Importe o repositório GitHub
4. Clique em "Deploy"

A landing page será publicada automaticamente a cada push para o GitHub!

## 📝 Licença

Este projeto está disponível para uso livre.

## 💬 Suporte

Para dúvidas ou sugestões, abra uma issue no repositório.

---

**Desenvolvido com ❤️ para empresas de energia solar**
