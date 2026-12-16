# FALHAS

| data | o que quebrou | menor correção | tipo |
|---|---|---|---|
| 16/12/2026 | Retradução do guia (`--idiomas`) apagou correções feitas à mão no ES ("mides tu pedido…"), porque elas não tinham passado por `--guarda` | depois de corrigir `corpo.en/es.html` à mão, rodar sempre `novo-guia.py <repo> --guarda` | infra |
| 16/12/2026 | Exemplos 2 e 3 (marcador de livraria, ficha-piada da oficina) passavam no método e não impressionavam ninguém; o Nei reprovou | filtro de 6 critérios obrigatórios em `metodo.md` (transformação visível sem ler, celular já ligado, plateia, "como fizeram isso?", status de quem posta, truque do produto) e "o uau vem antes do custo" no pedido mestre | prompt |
