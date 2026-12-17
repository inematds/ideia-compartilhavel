# FALHAS

| data | o que quebrou | menor correção | tipo |
|---|---|---|---|
| 17/12/2026 | Lote dos 3 vídeos demo marcou FALHOU nas 3 peças com os vídeos prontos e na fila do x3: o `rodar.sh` procura o `x3-item-*.txt` em `<id>/v1` e o `entrega.sh` grava em `<id>/` | falha falsa, nada reenviado; a espera dos links passou a ler o x3 direto (`ev-ideia-compartilhavel/embed/confere.py`). Proposta, não feita: `$(dirname "$O")` no `rodar.sh` modelo | infra |
| 16/12/2026 | Retradução do guia (`--idiomas`) apagou correções feitas à mão no ES ("mides tu pedido…"), porque elas não tinham passado por `--guarda` | depois de corrigir `corpo.en/es.html` à mão, rodar sempre `novo-guia.py <repo> --guarda` | infra |
| 16/12/2026 | Exemplos 2 e 3 (marcador de livraria, ficha-piada da oficina) passavam no método e não impressionavam ninguém; o Nei reprovou | filtro de 6 critérios obrigatórios em `metodo.md` (transformação visível sem ler, celular já ligado, plateia, "como fizeram isso?", status de quem posta, truque do produto) e "o uau vem antes do custo" no pedido mestre | prompt |
