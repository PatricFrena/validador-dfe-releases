# ValidadorDFe: versões

Aqui fica só o executável do ValidadorDFe. O código-fonte fica em outro repositório, privado.

O ValidadorDFe confere o XML da NF-e e da NFC-e 4.00 **antes** do envio para a SEFAZ e mostra todos os problemas de uma vez. Para cada um, diz o campo, o valor encontrado e o esperado, a rejeição que a SEFAZ daria e como corrigir. Já cobre as regras de IBS/CBS da reforma tributária e o CNPJ alfanumérico.

## Instalar

1. Instale o **.NET 10 Runtime** para Windows x64, se ainda não tiver: https://dotnet.microsoft.com/download/dotnet/10.0
2. Baixe o `validadordfe.exe` desta página e coloque numa pasta de sua escolha.

O executável ainda não é assinado: o Windows pode avisar "O Windows protegeu o computador". Clique em "Mais informações" e depois em "Executar assim mesmo".

## Usar

Abra o PowerShell ou o Prompt de Comando na pasta do executável:

```powershell
.\validadordfe.exe nota.xml                 # valida um arquivo
.\validadordfe.exe C:\xmls                  # valida todos os XML de uma pasta
.\validadordfe.exe nota.xml --json          # resultado em JSON, para integrar com outro sistema
.\validadordfe.exe --regras                 # lista as regras e as rejeições correspondentes
.\validadordfe.exe --versao
```

Para testar, use os arquivos da pasta `exemplos` (dados fictícios):

```text
> .\validadordfe.exe exemplos\nfe-com-erros.xml

INVÁLIDO nfe-com-erros.xml  (35261211222333000181550010000012341123456784)
  NFE002 [SEFAZ 502] número: na chave está "000001234", no campo está "000001235".
          em ide/nNF
  NFE004 [SEFAZ 237] CPF do destinatário "12345678900" é inválido.
          em dest/CPF
  ...
```

Código de saída: `0` = todos válidos, `1` = algum documento com erro, `2` = uso incorreto.

A validação roda no seu computador: o XML não é enviado para lugar nenhum.

## Aviso

Ferramenta de apoio: não substitui a validação oficial da SEFAZ. As novidades de cada versão estão em [NOVIDADES.md](NOVIDADES.md).

© 2026 Patric Frena
