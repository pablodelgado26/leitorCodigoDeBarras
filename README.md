# 📦 Leitor de Código de Barras

Sistema web completo para leitura de códigos de barras usando câmera e gerenciamento de produtos.

## 🚀 Funcionalidades

- ✅ Abrir câmera do dispositivo
- ✅ Ler diversos tipos de códigos de barras (EAN, UPC, Code 128, Code 39, etc.)
- ✅ Buscar produtos existentes pelo código de barras
- ✅ Cadastrar novos produtos
- ✅ Editar informações de produtos
- ✅ Excluir produtos
- ✅ Armazenamento local (LocalStorage)
- ✅ Interface responsiva e moderna
- ✅ Notificações visuais (Toast)

## 📋 Tipos de Códigos Suportados

- EAN-13 (padrão brasileiro)
- EAN-8
- UPC-A
- UPC-E
- Code 128
- Code 39
- Codabar
- Interleaved 2 of 5 (I2of5)

## 🎯 Como Usar

1. **Abrir o arquivo**: Abra o `index.html` em um navegador moderno

2. **Permissões**: Permita o acesso à câmera quando solicitado

3. **Escanear código**:
   - Clique no botão "Abrir Câmera"
   - Posicione o código de barras na área indicada
   - Aguarde a detecção automática

4. **Gerenciar produto**:
   - Se o produto já existir, as informações serão carregadas
   - Se for novo, preencha os dados e salve
   - Você pode editar ou excluir produtos da lista

## 🔧 Tecnologias Utilizadas

- **HTML5**: Estrutura da página
- **CSS3**: Estilização moderna com gradientes e animações
- **JavaScript (Vanilla)**: Lógica da aplicação
- **QuaggaJS**: Biblioteca para leitura de códigos de barras
- **LocalStorage**: Armazenamento persistente no navegador

## 📱 Compatibilidade

- ✅ Chrome (Desktop e Mobile)
- ✅ Firefox (Desktop e Mobile)
- ✅ Safari (Desktop e Mobile)
- ✅ Edge

**Importante**: O site precisa ser servido via HTTPS ou localhost para acessar a câmera por questões de segurança.

## 🌐 Como Executar

### Opção 1: Abrir diretamente
Simplesmente abra o arquivo `index.html` no navegador.

### Opção 2: Usar um servidor local
```bash
# Com Python 3
python -m http.server 8000

# Com Node.js (npx)
npx http-server

# Depois acesse http://localhost:8000
```

## 💾 Estrutura de Dados

Cada produto é armazenado com as seguintes informações:

```javascript
{
  id: 1234567890,
  barcode: "7891234567890",
  name: "Nome do Produto",
  description: "Descrição opcional",
  price: 10.50,
  stock: 100,
  category: "alimentos",
  createdAt: "2025-11-06T...",
  updatedAt: "2025-11-06T..."
}
```

## 🎨 Personalização

Você pode personalizar as cores editando o arquivo `style.css`:

- **Cores principais**: Busque por `#667eea` e `#764ba2`
- **Categorias**: Adicione mais opções no `<select>` de categoria
- **Layout**: Ajuste o grid de produtos alterando `grid-template-columns`

## 📝 Observações

- Os dados são salvos localmente no navegador (LocalStorage)
- Limpar dados do navegador apagará todos os produtos
- A câmera só funciona em ambientes seguros (HTTPS ou localhost)
- Para produção, considere usar um backend para armazenamento permanente

## 🔐 Segurança

- Nenhum dado é enviado para servidores externos
- Tudo funciona 100% offline após carregar a página
- A biblioteca QuaggaJS é carregada via CDN

## 🐛 Solução de Problemas

**Câmera não abre:**
- Verifique se deu permissão para acessar a câmera
- Use HTTPS ou localhost
- Teste em outro navegador

**Código não é detectado:**
- Melhore a iluminação
- Mantenha o código estável e focado
- Teste com códigos de barras de boa qualidade
- Aproxime ou afaste a câmera

**Dados desaparecem:**
- Não limpe os dados do navegador
- Exporte os dados antes de limpar o cache
- Considere implementar backup em nuvem

## 📄 Licença

Livre para uso pessoal e comercial.
