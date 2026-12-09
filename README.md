# Aceitação de lotes de concreto (NBR 12655:2022)

Calcula o fck,est de um lote e decide aceitar ou abrir não conformidade:
amostragem parcial (6 ≤ n < 20 e n ≥ 20), total e caso excepcional.

## Rodar
    pip install -r requirements.txt pytest
    pytest                 # testes
    streamlit run app.py   # interface

## Deploy
Suba os arquivos no GitHub e publique em share.streamlit.io (arquivo: app.py).

## Aviso
Projeto didático baseado nos slides da Aula 23 (MCC I, UFMT). Confira os
coeficientes (Tabela 9) e as regras na norma. ψ6 para n = 9, 11, 13, 15 é
interpolado linearmente: verifique esse critério na sua cópia da norma.
