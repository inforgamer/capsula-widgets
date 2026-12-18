# Catálogo de widgets da Cápsula

`catalogo.json` lista os widgets que a Cápsula oferece em Configurações > Widgets.

Cada item:

```json
{ "Id": "Exemplo", "Name": "Exemplo", "Description": "O que ele faz", "Photo": "https://…/foto.png",
  "Version": "1.0.0", "Url": "https://github.com/inforgamer/capsula-widgets/releases/download/Exemplo-1.0.0/Exemplo-1.0.0.zip",
  "Sha256": "…", "Sdk": 1, "Signature": "…" }
```

O zip vai como anexo de uma release deste repositório. A Cápsula só instala por https, e só se o SHA-256, o Id e a versão do pacote baterem com o catálogo e se o zip tiver a assinatura do autor (`Signature`). Um item sem assinatura válida é recusado.
