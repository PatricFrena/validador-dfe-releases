# ValidadorDFe: versões

Aqui ficam só o instalador e os pacotes do ValidadorDFe. O código-fonte fica em outro repositório, privado.

O ValidadorDFe confere o XML da NF-e e da NFC-e 4.00 **antes** do envio para a SEFAZ e mostra todos os problemas de uma vez. Para cada um, diz o campo, o valor encontrado e o esperado, a rejeição que a SEFAZ daria e como corrigir. Já cobre as regras de IBS/CBS da reforma tributária e o CNPJ alfanumérico.

## Instalar

1. Baixe o [`FrenaTecnologia.ValidadorDFe-win-Setup.exe`](https://github.com/PatricFrena/validador-dfe-releases/raw/main/FrenaTecnologia.ValidadorDFe-win-Setup.exe) e execute.
2. Se o computador não tiver o .NET 10, o instalador oferece instalar.
3. Abra um terminal novo: o comando `validadordfe` já funciona em qualquer pasta.

O instalador ainda não é assinado com certificado de código: o Windows pode avisar "O Windows protegeu o computador". Clique em "Mais informações" e depois em "Executar assim mesmo".

## Atualização automática

Depois de instalado, o ValidadorDFe se atualiza sozinho. Ao rodar, ele consulta este repositório (no máximo uma vez por hora), baixa a versão nova em segundo plano e a aplica quando termina; a próxima execução já usa a versão nova.

A lista de versões (`releases.win.json`) é **assinada digitalmente**. O programa só aceita uma atualização se a assinatura (`releases.win.json.sig`) conferir com a chave embutida nele, e confere cada pacote baixado pelo SHA-256 que está nessa lista. Uma lista alterada ou sem assinatura é recusada.

```powershell
validadordfe --atualizar        # verifica agora
validadordfe nota.xml --sem-atualizar
```

## Usar

```powershell
validadordfe nota.xml                 # valida um arquivo
validadordfe C:\xmls                  # valida todos os XML de uma pasta
validadordfe nota.xml --json          # resultado em JSON, para integrar com outro sistema
validadordfe --regras                 # lista as regras e as rejeições correspondentes
validadordfe --versao
```

Para testar, baixe os arquivos da pasta `exemplos` (dados fictícios):

```text
> validadordfe exemplos\nfe-com-erros.xml

INVÁLIDO nfe-com-erros.xml  (35261211222333000181550010000012341123456784)
  NFE002 [SEFAZ 502] número: na chave está "000001234", no campo está "000001235".
          em ide/nNF
  NFE004 [SEFAZ 237] CPF do destinatário "12345678900" é inválido.
          em dest/CPF
  ...
```

Código de saída: `0` = todos válidos, `1` = algum documento com erro, `2` = uso incorreto.

A validação roda no seu computador: o XML não é enviado para lugar nenhum.

## Desinstalar

Configurações do Windows → Aplicativos → ValidadorDFe → Desinstalar.

## Aviso

Ferramenta de apoio: não substitui a validação oficial da SEFAZ. As novidades de cada versão estão em [NOVIDADES.md](NOVIDADES.md).

© 2026 Patric Frena
