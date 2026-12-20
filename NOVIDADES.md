# Novidades

## 0.4.0 (19/12/2026)
- Novo instalador: instala o .NET 10 se faltar e deixa o comando `validadordfe` disponível em qualquer terminal.
- Atualização automática: o programa verifica este repositório, baixa a versão nova em segundo plano e aplica ao terminar.
- Atualizações assinadas digitalmente: só é aceita a versão publicada pelo autor.
- Novos comandos `--atualizar` e `--sem-atualizar`.
- Quem usava o `validadordfe.exe` avulso da 0.3.1: instale pelo instalador para passar a receber as atualizações.

## 0.3.1 (19/12/2026)
- Primeira versão distribuída como executável (`validadordfe.exe`).
- 20 regras: chave de acesso, CNPJ (inclusive alfanumérico) e CPF, data de emissão, município, CFOP, NCM, CST/CSOSN conforme o CRT, DIFAL, totais, pagamentos e troco.
- Reforma tributária: cálculo de IBS/CBS por item, totais do IBSCBSTot e cClassTrib × CST.
- Saída em texto ou JSON; validação de uma pasta inteira de uma vez.
