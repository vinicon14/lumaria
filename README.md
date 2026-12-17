# 🌙 Lumaria

**Versão 7.1.7 · builds para Windows, Linux e Android**

Esta pasta reúne os pacotes jogáveis da versão **7.1.7**. Os executáveis grandes ficam nos arquivos da versão do GitHub, em vez de serem misturados ao histórico do código.

## ⬇️ Downloads

Acesse [Releases](https://github.com/vinicon14/lumaria/releases/latest) e baixe o arquivo da sua plataforma:

| Plataforma | Arquivo | Como usar |
|---|---|---|
| Windows x64 | `Lumaria-v7.1.7-Windows-x64.zip` | Extraia o ZIP e abra `Lumaria-v7.1.7.exe`. |
| Windows x64 | `Lumaria-v7.1.7.exe` | Executável separado, como alternativa ao ZIP. |
| Linux x86_64 | `Lumaria-v7.1.7-Linux-x86_64.tar.gz` | Extraia o pacote e execute `lumia.x86_64`. |
| Linux x86_64 | `lumia.x86_64` | Executável separado, como alternativa ao pacote. |
| Android | `Lumaria-v7.1.7.apk` | Instale o APK no dispositivo Android. |
| Android | `Lumaria-v7.1.7.apk.idsig` | Arquivo auxiliar associado ao APK. |

> No Linux, se o arquivo não iniciar por falta de permissão, execute `chmod +x lumia.x86_64` e tente novamente.

## 📦 Estrutura

```text
Lumaria-v7.1.7/
├── android/             # APK e arquivo auxiliar
├── linux/               # Executável Linux x86_64
├── windows/             # Executável Windows x64
├── Lumaria-v7.1.7-Linux-x86_64.tar.gz
├── Lumaria-v7.1.7-Windows-x64.zip
├── README.md
└── SHA256SUMS.txt       # hashes para conferir os arquivos
```

## 🔐 Verificação dos arquivos

O arquivo [`SHA256SUMS.txt`](SHA256SUMS.txt) contém o SHA-256 de cada build desta versão. Compare o hash do arquivo baixado com o correspondente da lista para conferir se o download chegou íntegro.

## ℹ️ Sobre esta publicação

Esta distribuição contém **builds prontos para jogar** da versão 7.1.7. O código-fonte não está incluído na pasta de builds fornecida.
