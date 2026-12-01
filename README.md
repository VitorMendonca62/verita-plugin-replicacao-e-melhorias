# Replicação do VeritaPlugin — Etapa 01

**Artigo:** Norões, B. A.; Rocha, B. M. S.; Motta, R. *VeritaPlugin: Uma Extensão de Navegador para Detecção Semântica de Fraudes no Facebook*. SBSeg 2026. DOI [10.5753/sbseg.2026.26924](https://doi.org/10.5753/sbseg.2026.26924).
**Equipe:** Vitor Mendonça, Julia Nunes e Luis Felipe. **Execução:** 20/10/2026.

Este repositório reúne **todos os insumos obtidos durante a replicação**: logs, amostras, modelos, imagens, tabelas, scripts e ambiente. A lista completa, arquivo por arquivo, com tamanho, hash SHA-256 e origem de cada um, está em `insumos/tabelas/_controle/manifesto_sha256.csv`.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `insumos/logs/` | Logs de instalação, preparação, baseline, treinamento Colab, servidores e controle de gasto |
| `insumos/amostras/` | Splits regenerados, predições, 190 entradas/saídas GPT-4o (brutas e filtradas), prompts e páginas de teste |
| `insumos/modelos/` | **Modelo BERTimbau treinado pela equipe** (1ª execução, holdout, Colab T4, em `bert_colab_holdout/`; 2ª execução, 26/10, em `bert_colab_execucao2/`: config e tokenizer aqui, pesos no Hugging Face), metadados do checkpoint público das autoras e do modelo do retreino |
| `insumos/imagens/` | Gráficos derivados dos resultados e capturas de tela reais da extensão e da réplica |
| `insumos/tabelas/` | Métricas por fold e por classe, matrizes de confusão, auditorias, latências, custos e reanálises (CSV/JSON) |
| `insumos/scripts/` | Scripts do treinamento BERT, notebook Colab, patches e extensão adaptada para localhost |
| `insumos/ambiente/` | Versões, lockfiles, GPU, commits e proveniência |

Dentro de cada tipo, as subpastas indicam o experimento: `baseline_tfidf_svm`, `bert_treinamento_colab`, `bert_checkpoint_publicado`, `dados_splits_regenerados`, `dados_auditoria`, `rag_filtro_e_reanalise`, `gpt4o_piloto`, `gpt4o_v1_v2_v3`, `extensao_integrada_checkpoint_publicado`, `extensao_integrada_bert_colab`, `api_e_replica`, `reanalise_sus_juridico`, `comparacao`, `retreino_dataset_unificado` e `tfidf_retreino`.

## Resultados principais

| Métrica | Artigo | Esta replicação | Leitura |
|---|---:|---:|---|
| Baseline TF-IDF+SVM, F1-macro CV | ≈0,67 | 0,703 ± 0,028 | +3,34 pp; o valor do artigo é arredondado e o README atual das autoras informa 0,711 |
| BERTimbau, F1-macro CV k=5 | 0,763 ± 0,034 | 0,766 ± 0,036 | 4 de 5 folds idênticos aos das autoras; o fold 2 difere em +1,14 pp |
| BERTimbau, F1-macro holdout | 0,828 | 0,688 | 31/45 contra 37/45; Fisher p ≈ 0,22 (n=45, sem significância) |
| Latência clique→modal | não quantificada | 2,3–4,7 s (n=12) | 80–90% do tempo (mediana) é a chamada ao GPT-4o |
| SUS / avaliação jurídica | trabalho futuro | 87,0 / 49 de 72 pertinentes | Reanálise dos dados das autoras, sem novos participantes |

Gráfico-resumo: `insumos/imagens/comparacao/artigo_vs_replicacao.png`.

## Retreino com o dataset unificado (16–17/11/2026)

O BERTimbau foi retreinado com o novo dataset `BrScamsFacebook_Unificado_2.xlsx` (756 mensagens, 751 após remover duplicatas), com o mesmo pipeline e 33 treinos no Colab (T4). Os insumos ficam na subpasta `retreino_dataset_unificado` de cada tipo em `insumos/` (logs, ambiente, tabelas, amostras, scripts e modelo), e o notebook em `insumos/scripts/colab/Retreino_BERTimbau_Unificado_Colab_v3.ipynb`.

- **O dataset novo melhora o modelo:** no Facebook, fora da amostra, acurácia 0,40 → 0,55 e F1 macro 0,40 → 0,53 (p = 0,02).
- **Não substituiu o modelo do plugin:** F1 Seguro 0,43, golpes perdidos 19%, e o modelo ainda aprende o estilo da fonte. O modelo candidato não foi instalado. Os pesos estão no Hugging Face ([`VitorMendonca62/veritaplugin-bert-retreino-unificado`](https://huggingface.co/VitorMendonca62/veritaplugin-bert-retreino-unificado), revisão `d2db9dc4`) e não neste repositório; baixe e confira os hashes com `insumos/scripts/baixar_modelo_hf.py` (ver abaixo).
- **O gargalo é o dado:** poucas mensagens seguras do Facebook e classes acopladas às fontes.

### Linha de base TF-IDF no retreino (24/11/2026)

A configuração TF-IDF + LinearSVC das autoras foi rodada no Colab com o mesmo protocolo e os mesmos folds do retreino. Insumos na subpasta `tfidf_retreino` de cada tipo em `insumos/`.

- **Fora da amostra, o TF-IDF empata com o BERTimbau:** no braço B, 33 contra 33 acertos nas 60 mensagens do Facebook (F1 macro 0,534 contra 0,532; McNemar p = 1,00). Nenhuma diferença entre os dois é significativa em nenhum braço.
- **O script original das autoras dá 0,711 ± 0,027 no Colab**, igual ao README delas; o artigo diz ≈0,67.

## Quem produziu o quê

- **Execução (20/10/2026):** ambiente, baseline, splits, auditorias, treinamento BERT no Colab, API local, extensão no Chromium, 190 chamadas GPT-4o (custo estimado em US$ 1,02, com teto de US$ 3) e reanálises.
- **Revisão (20/10/2026):** conferência dos números contra os dados brutos; tabelas e gráficos complementares; teste estatístico do holdout; comparação fold a fold; organização dos insumos; manifesto SHA-256; reexecução de verificação do baseline (predições idênticas byte a byte, ver `insumos/logs/revisao/`).

## Como reproduzir

Os scripts da execução usam caminhos relativos ao layout original (`evidencias/autores`, `evidencias/execucao`); a correspondência entre esse layout e este repositório está em `insumos/tabelas/_controle/mapa_caminhos.csv`. As dependências estão em `insumos/ambiente/ambiente_e_proveniencia/pacote_requirements-lock.txt`. O treinamento BERT usa o notebook `insumos/scripts/colab/Treinar_BERTimbau_VeritaPlugin_v3.ipynb` em GPU (T4: cerca de 20 min). As chamadas ao GPT-4o exigem uma chave própria e um teto de gasto: não reexecute sem autorização de orçamento.

**Pesos dos modelos da equipe:** para não pesar no repositório, os pesos (`model.safetensors`, 436 MB cada) estão no Hugging Face, em repositórios públicos com revisão fixa. O `modelo_download.json` de cada pasta registra repositório, revisão, URL e sha256 de cada arquivo. Para baixar e conferir os hashes (só biblioteca padrão; um hash diferente interrompe o script):

```bash
python3 -I insumos/scripts/baixar_modelo_hf.py insumos/modelos/bert_colab_holdout/modelo_download.json
python3 -I insumos/scripts/baixar_modelo_hf.py insumos/modelos/bert_colab_execucao2/modelo_download.json
python3 -I insumos/scripts/baixar_modelo_hf.py insumos/modelos/retreino_dataset_unificado/modelo_download.json
```

| Modelo | Hugging Face | Revisão |
|---|---|---|
| Replicação, 1ª execução (20/10) | [`VitorMendonca62/veritaplugin-bert-replicacao-holdout`](https://huggingface.co/VitorMendonca62/veritaplugin-bert-replicacao-holdout) | `e773157a` |
| Replicação, 2ª execução (26/10) | [`VitorMendonca62/veritaplugin-bert-replicacao-execucao2`](https://huggingface.co/VitorMendonca62/veritaplugin-bert-replicacao-execucao2) | `2252be93` |
| Retreino, modelo B (não instalado) | [`VitorMendonca62/veritaplugin-bert-retreino-unificado`](https://huggingface.co/VitorMendonca62/veritaplugin-bert-retreino-unificado) | `d2db9dc4` |

Os dois primeiros comandos recolocam os pesos em `insumos/modelos/bert_colab_holdout/` e `insumos/modelos/bert_colab_execucao2/`, que já têm config e tokenizer; o terceiro baixa o modelo do retreino para `insumos/modelos/retreino_dataset_unificado/modelo_candidato/`.

**Modelo das autoras:** `brunanoroes/veritaplugin-bert`, revisão `d05bc15ad4821dbf629ca9473fc30387299b44de` (ver `insumos/modelos/bert_checkpoint_publicado/modelo_download.json`). O checkpoint não foi copiado, porque é material das autoras e está disponível publicamente.

## Segurança

Nenhuma chave de API está neste repositório. As amostras contêm textos e URLs reais de golpes; não abra links.
