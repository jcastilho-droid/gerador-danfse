# Gerador de DANFSe

Gera o DANFSe (Documento Auxiliar da NFS-e, padrão nacional, NT 008) a partir dos XMLs das notas, direto no navegador.

- Arraste vários XMLs de uma vez, ou um `.zip` com eles.
- A situação de cada nota (válida, cancelada ou substituída) vem dos XMLs de evento soltos junto:
  cancelamento (`e101101`, `e105104`, `e305101`) → cancelada; cancelamento por substituição (`e105102`) → substituída.
  Nota sem evento sai como válida, com alerta para conferir no Portal Nacional.
- Baixe cada PDF ou todos num `.zip`.

**Privacidade:** os XMLs são processados no navegador de quem usa e não são enviados para nenhum servidor.

## Como funciona

O motor de geração é o projeto oficial `calculadora-rtc-gerador-danfse` da Receita Federal (licença MIT),
compilado para WebAssembly (`danfse.wasm`, a partir de `cmd/danfse-wasm`). Bibliotecas incluídas: JSZip 3.10.1 e pdf.js 3.11.174.

Para recompilar o motor:

```bash
GOOS=js GOARCH=wasm CGO_ENABLED=0 go build -ldflags="-s -w" -o danfse.wasm ./cmd/danfse-wasm
cp "$(go env GOROOT)/lib/wasm/wasm_exec.js" .   # use o wasm_exec.js da mesma versão do Go
```

## Publicação

Site estático: GitHub Pages servindo a branch `main`, pasta raiz.
