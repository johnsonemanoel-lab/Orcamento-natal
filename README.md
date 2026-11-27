# Orcamento-natal

Aplicação web estática para controle de orçamento de roupas e vestuário de fim de ano (**Johnson**, **Leandra**, **Emanuel** e **Outros Gastos**), migrada do **Firebase Realtime Database** para o **Cloud Firestore**.

## Por que Cloud Firestore?

- **Sincronização em tempo real nativa (`onSnapshot`)**: elimina o *polling* a cada 10 segundos e evita sobrescrever o orçamento inteiro quando dois celulares editam itens ao mesmo tempo.
- **Operações atômicas por item**: cada peça fica em um documento próprio na coleção `orcamento_itens`, enquanto as metas gerais ficam em `orcamento/config`.
- **Cache offline automático (`persistentLocalCache`)**: continua funcionando sem internet e sincroniza automaticamente quando a conexão retorna.
- **Sincronização inicial segura**: verifica o estado remoto (`getDoc`/`getDocs`) antes de ativar os listeners `onSnapshot`, evitando que dados locais sejam sobrescritos antes do envio inicial.
- **Backup e Restauração em JSON**: botões integrados no modal de configurações para **Exportar Backup (JSON)**, **Importar Backup (JSON)** e **Enviar Locais p/ Nuvem**.

## Como configurar o Cloud Firestore

1. Acesse o [Console do Firebase](https://console.firebase.google.com/) e selecione o projeto **`orcamento-natal`**.
2. No menu lateral, clique em **Criação → Firestore Database → Criar banco de dados**.
3. Na aba **Regras** do Firestore, publique as regras abaixo:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /orcamento/{docId} {
      allow read, write: if true;
    }
    match /orcamento_itens/{itemId} {
      allow read, write: if true;
    }
  }
}
```

4. Em **Configurações do projeto (⚙️) → Seus aplicativos → Web**, copie o objeto `firebaseConfig` (`apiKey`, `authDomain`, `projectId`, `appId`).
5. Você pode configurar de duas formas:
   - **Pela interface do app**: clique no botão de status do banco no cabeçalho, cole o snippet `firebaseConfig` (ou preencha os campos) e clique em **Salvar e Conectar**.
   - **Diretamente no código (para todos os dispositivos)**: preencha `DEFAULT_FIREBASE_CONFIG` no `index.html` e envie para o GitHub.
