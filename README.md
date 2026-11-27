# Orcamento-natal

Aplicação web estática para controle de orçamento de roupas e vestuário de fim de ano (**Johnson**, **Leandra**, **Emanuel** e **Outros Gastos**), conectada ao Firebase (`orcamento-natal-default-rtdb`) via **SDK Modular WebSocket (`firebase-database.js` v11)**.

## Por que essa arquitetura é estável?

- **Conexão automática sem API Key manual**: conecta diretamente ao projeto `orcamento-natal` assim que o site abre em qualquer celular ou computador.
- **Sincronização em tempo real via WebSocket (`onValue`)**: elimina o *polling* REST antigo (que rodava a cada 10 segundos).
- **Operações atômicas por item (`orcamento_v3/itens/{itemId}`)**: cada peça é gravada, marcada (`OK`) ou removida individualmente, sem sobrescrever o orçamento inteiro quando duas pessoas editam ao mesmo tempo.
- **Cache offline + Backup JSON**: mantém os dados em `localStorage` (`orcamento_natal_dados_v4`) e oferece botões para **Exportar Backup (JSON)**, **Importar Backup (JSON)** e **Enviar Locais p/ Nuvem**.

## Regras no Firebase Console

No [Console do Firebase](https://console.firebase.google.com/), em **Realtime Database → Regras**, mantenha:

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```
