# 🔐 Criptografia de Dados em Python (`cryptography`)

Projeto prático desenvolvido em **Python** para demonstrar a proteção de informações e dados sensíveis utilizando criptografia simétrica autenticada com a biblioteca oficial `cryptography` (módulo **Fernet**).

## 🎯 Funcionalidades

* **Gerenciamento de Chaves:** Geração automática e carregamento seguro da chave criptográfica (`chave_secreta.key`).
* **Criptografia Simétrica:** Transformação de textos e registros de dados em *tokens* criptografados ilegíveis sem a chave correspondente.
* **Descriptografia Segura:** Restauração do conteúdo original garantindo a integridade e autenticidade da mensagem.

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* **Cryptography (`fernet`):** Implementação padrão da indústria baseada em AES-128 (modo CBC) e assinatura HMAC-SHA256.

## 🚀 Como executar

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
   cd seu-repositorio
