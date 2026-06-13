# SHIN KAGE CRIPTO

Rádio Tático Seguro com Criptografia End-to-End.

## Funcionalidades

- Botão grande **LIGAR / DESLIGAR** (conexão automática)
- PTT (Push To Talk) com confirmação visual forte
- Criptografia E2E automática (WebRTC DTLS + SRTP)
- Funciona como PWA (instalável no celular)
- Interface minimalista e tática

## Como usar

### Modo Rápido (Local)

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/shin-kage-crypto.git
cd shin-kage-crypto

# Sirva com qualquer servidor estático
python -m http.server 8000
```

Acesse: `http://localhost:8000`

### Como PWA no Celular

1. Abra o link no Chrome/Safari do celular
2. Toque em **"Instalar no Celular"**
3. Confirme a instalação
4. O app aparecerá na tela inicial

## Estrutura do Projeto

```
shin-kage-crypto/
├── index.html      # Aplicação principal
├── manifest.json   # Configuração PWA
├── sw.js           # Service Worker (offline)
└── README.md
```

## Tecnologias

- WebRTC (PeerJS)
- Progressive Web App (PWA)
- Vanilla JavaScript + CSS

## Segurança

- Toda comunicação é criptografada end-to-end por padrão do WebRTC
- Não armazena dados sensíveis localmente

---

**Desenvolvido para operações táticas Shin Kage**