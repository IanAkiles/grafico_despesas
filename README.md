# Gráfico de Despesas

Aplicativo desktop em Python com Tkinter e Matplotlib para agrupar valores por categoria e visualizar as despesas em um gráfico. Os dados ficam em memória durante a sessão.

## Executar

Com Python e Tkinter instalados, abra o terminal na pasta do repositório:

```sh
python -m pip install matplotlib
python cod.txt
```

O arquivo [`cod.txt`](cod.txt) contém código Python e pode ser passado diretamente ao interpretador.

## Primeiro gráfico

Adicione `Mercado` com `25.50` e depois `Mercado` com `14.50`. O gráfico de barras deve agrupar as duas entradas em R$ 40,00. Use ponto para os centavos (`25.50`), pois a versão atual não aceita vírgula no campo de valor. Fechar o aplicativo encerra a sessão e descarta os dados.
