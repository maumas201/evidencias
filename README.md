# Índice técnico de implementação e evidências

**Integração de dados do SIH/SUS e do CNES no Distrito Federal — TCC de Sistemas de Informação (UDF)**

[Repositório do projeto](https://github.com/maumas201/tcc-bi-hospitais-df-final) · [Revisão avaliada](https://github.com/maumas201/tcc-bi-hospitais-df-final/tree/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b) · [Índice original de evidências](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/indice_evidencias.md) · [Matriz de testes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/matriz_testes.csv)

Índice de navegação complementar para os códigos, dados agregados e registros de avaliação publicados no repositório original. Os links de implementação apontam para a revisão avaliada e os intervalos de linhas relevantes; a documentação complementar aponta para os arquivos publicados em `main`. Não representa uma nova execução ou alteração do protótipo.

## Resultados centrais

| Medida | Resultado |
|---|---:|
| Arquivos DBC / competências | 39 / 13 |
| Registros de AIH conservados | 265.907 |
| Valor aprovado conservado | R$ 469.282.753,25 |
| Pares estabelecimento–competência conferidos | 427 |
| Pares com divergência interna | 0 |
| Testes de regressão aprovados | 7 |
| Comparações de indicadores sem divergência | 6.832 |
| Tabelas reconstruídas | 5 de 5 |
| Diferença líquida painel − TABNET | 20 registros / R$ 45.805,79 |

## Evidências centrais — códigos, entradas e resultados

[Conservação](#conservação-global-e-por-chave) · [Regressão](#testes-de-regressão) · [Indicadores](#auditoria-complementar-de-indicadores) · [Rastreabilidade](#rastreabilidade-e-integridade) · [Reprodutibilidade](#reprodutibilidade) · [Cardinalidade](#cardinalidade-e-agregação) · [Demais verificações](#demais-verificações-e-componentes) · [Índice completo](#1-fontes-preparação-e-integração)

### Conservação global e por chave

**Entrada:** RD histórico validado; ST e LT para integração. [Manifesto dos 39 DBC](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/manifesto_publico.csv) · [Proveniência das fontes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/fontes/README.md).

**Resultado:** 265.907 registros e R$ 469.282.753,25 conservados; 427 chaves CNES + competência, zero divergências internas. Cada chave representa uma linha agregada, não uma AIH individual.

**Verificação global.** A função agrega RD e LT separadamente, realiza LEFT JOIN preservando as chaves da produção e exige unicidade das chaves dos dois lados com `validate="one_to_one"`. Compara a quantidade original com a soma integrada e os valores financeiros em centavos. Unicidade não implica correspondência obrigatória à direita.

[core.py · linhas 143–155](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L143-L155)

```python
def integrate(rd, st, lt):
    p, b = production(rd), beds(lt)
    view = p.merge(b, on=KEY, how="left", validate="one_to_one", indicator="juncao_lt")
    view = view.merge(st[KEY], on=KEY, how="left", validate="one_to_one", indicator="juncao_st")
    view["aih_por_leito_sus"] = view.aih_registros.div(view.leitos_sus.where(view.leitos_sus.gt(0)))
    if int(view.aih_registros.sum()) != len(rd):
        raise AssertionError("Conservação das AIHs falhou")
    before = strict_sum(rd.valor_centavos)
    after = strict_sum(view.valor_total_centavos)
    if before != after:
        raise AssertionError("Conservação do valor falhou")
    return view
```


**Auditoria por chave.** `itertuples()` percorre o RD validado; `k` é a tupla CNES/competência; `Counter` acumula contagens em `n[k]` e centavos em `v[k]`. Ausência financeira mantém total desconhecido. Depois compara cada linha integrada, rejeitando chaves inesperadas, duplicadas, divergentes ou perdidas. O recálculo não usa as funções principais de agregação.

[auditoria.py · linhas 6–31](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/auditoria.py#L6-L31)

```python
def conferir_chaves(rd, visao):
    n, v, incompletas = Counter(), Counter(), set()
    for r in rd.itertuples():
        k = (r.CNES, r.competencia)
        n[k] += 1
        if pd.isna(r.VAL_TOT) or str(r.VAL_TOT).strip() == "":
            incompletas.add(k)
        else:
            v[k] += int(Decimal(str(r.VAL_TOT)) * 100)
    observadas = set()
    registros = []
    for r in visao.itertuples():
        k = (r.CNES, r.competencia)
        if k in observadas or k not in n:
            raise ValueError(f"Chave inesperada ou repetida: {k}")
        observadas.add(k)
        centavos = None if pd.isna(r.valor_total_centavos) else int(r.valor_total_centavos)
        previsto = None if k in incompletas else v[k]
        if int(r.aih_registros) != n[k] or centavos != previsto:
            raise ValueError(f"Divergência na chave {k}")
        registros.append(dict(cnes=k[0], competencia=k[1], registros_antes=n[k],
                              registros_depois=int(r.aih_registros), centavos_antes=previsto,
                              centavos_depois=centavos))
    if observadas != set(n):
        raise ValueError("Produção perdida na integração")
    return registros
```


**Execução e gravação.** O processamento chama a auditoria em cada competência. Se a auditoria falhar, não chega à gravação normal das saídas finais.

[analisar.py · linhas 59–64](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L59-L64)

```python
    for m in MESES:
        with TemporaryDirectory() as temp:
            rd, st, lt = [prepare(ler_dbc(coleta / m / f"{t}DF{m[2:]}.dbc", t, Path(temp)), t, m) for t in PASTAS]
        view = integrate(rd, st, lt)
        audit = conferir_chaves(rd, view)
        ref = pilot(rd, st, lt)
```

[analisar.py · linhas 78–85](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L78-L85)

```python
    for r in hashes:
        r["depois"] = hash_arquivo(coleta / r["competencia"] / r["arquivo"])
        assert r["depois"] == r["antes"]
    salvar(hashes, "hashes.csv")
    salvar(mensal, "mensal.csv")
    salvar(chaves, "conservacao.csv")
    salvar(pd.concat(painel), "painel.csv")
```


**Exemplo real — Hospital de Base, CNES 0010456, 202506:** 2.511 registros e 759.038.295 centavos (R$ 7.590.382,95) antes/depois. O controle conserva contagens e somas por chave, não todos os atributos individuais do RD.

**Saídas:** [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) · [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) · [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv) · [resultado.json](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/resultado.json) · [Reconstrução Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/reconstrucao_integral.md).

### Testes de regressão

**Entrada:** dados sintéticos criados no código com pandas, constantes e arquivos temporários. Não depende dos DBC históricos. `unittest` executa os casos; `assertEqual` confere igualdade, `assertTrue` confere condição, `assertRaises` exige uma exceção esperada.

**Casos 1–4: conservação e chaves.** O setUp cria dois hospitais fictícios A/B com R$ 10 e R$ 20; a saída correta contém uma AIH por hospital e 1000/2000 centavos. No cenário de erro compensado, a saída é 1100/1900 centavos: o total permanece 3000, mas a auditoria deve detectar a diferença por chave. `iloc[:1]` remove uma unidade; `pd.concat` duplica a saída.

[test_conservacao_serie.py · linhas 10–22](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L10-L22)

```python
class Auditoria(unittest.TestCase):
    def setUp(self):
        self.rd=pd.DataFrame([["A","202506","10.00"],["B","202506","20.00"]],columns=["CNES","competencia","VAL_TOT"])
        self.v=pd.DataFrame([["A","202506",1,1000],["B","202506",1,2000]],columns=["CNES","competencia","aih_registros","valor_total_centavos"])
    def test_dois_hospitais(self):
        self.assertEqual(len(conferir_chaves(self.rd,self.v)),2)
    def test_erros_compensados_no_total(self):
        self.v["valor_total_centavos"]=[1100,1900]
        with self.assertRaises(ValueError): conferir_chaves(self.rd,self.v)
    def test_unidade_perdida(self):
        with self.assertRaises(ValueError): conferir_chaves(self.rd,self.v.iloc[:1])
    def test_chave_repetida(self):
        with self.assertRaises(ValueError): conferir_chaves(self.rd,pd.concat([self.v,self.v]))
```


| Caso | Alteração | Resultado esperado |
|---|---|---|
| Dois hospitais | Dados corretos | 2 chaves aceitas |
| Erros compensados | 1100 e 1900 centavos | ValueError |
| Unidade perdida | Somente primeira linha | ValueError |
| Chave repetida | Duplica tabela de saída | ValueError |

**Casos 5–6: cobertura, falha e retomada.** Verifica 13 competências × 3 bases e simula falha de aquisição com `patch`, resposta temporária, reutilização de arquivo íntegro sem novo download e rejeição após alteração dos bytes. Não mede disponibilidade real do servidor DATASUS.

[test_conservacao_serie.py · linhas 24–42](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L24-L42)

```python
class Resposta(io.BytesIO):
    def geturl(self): return "ftp://fixture"

class Coleta(unittest.TestCase):
    def test_cobertura_prevista(self):
        self.assertEqual(len({(m,t) for m in MESES for t in PASTAS}),39)
    def test_falha_retomada_e_integridade(self):
        amostra=bytearray(64);amostra[0]=3;amostra[8]=33
        with tempfile.TemporaryDirectory() as temp:
            base=Path(temp)
            with patch("serie.urlopen",side_effect=OSError("indisponível")):
                self.assertEqual(obter(base,"202506","RD","teste",1)["status"],"falha")
            with patch("serie.urlopen",return_value=Resposta(amostra)) as url:
                a=obter(base,"202506","RD","teste",1)
                self.assertEqual(a["status"],"obtido")
                self.assertEqual(obter(base,"202506","RD","teste",1),a)
                self.assertEqual(url.call_count,1)
            (base/"202506"/a["arquivo"]).write_bytes(b"mudou")
            with self.assertRaises(ValueError): obter(base,"202506","RD","teste",1)
```


**Caso 7: zero e ausência.** RD contém duas unidades; ST cadastra ambas; LT registra apenas a primeira, com 3 leitos existentes e 0 SUS. A razão não é calculável nas duas, mas zero e ausência permanecem distintos. A produção total continua 2 registros.

[test_conservacao_serie.py · linhas 44–57](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L44-L57)

```python
class Denominador(unittest.TestCase):
    def test_ausente_e_zero(self):
        from tccbi.core import integrate, prepare
        rd=pd.DataFrame(dict(CNES=["123","456"],ANO_CMPT=["2025"]*2,MES_CMPT=["06"]*2,
                             MUNIC_MOV=["530010"]*2,N_AIH=["1","2"],IDENT=["1"]*2,
                             ESPEC=["1"]*2,DIAS_PERM=["3","6"],VAL_TOT=["100.00","250.00"]))
        st=pd.DataFrame(dict(CNES=["123","456"],COMPETEN=["202506"]*2,CODUFMUN=["530010"]*2))
        lt=pd.DataFrame(dict(CNES=["123"],COMPETEN=["202506"],CODUFMUN=["530010"],
                             TP_LEITO=["1"],CODLEITO=["1"],QT_EXIST=["3"],QT_SUS=["0"]))
        view=integrate(*(prepare(df,t,"202506") for df,t in zip([rd,st,lt],["RD","ST","LT"]))).set_index("CNES")
        self.assertTrue(view.aih_por_leito_sus.isna().all())
        self.assertEqual(view.loc["0000123","leitos_sus"],0)
        self.assertTrue(pd.isna(view.loc["0000456","leitos_sus"]))
        self.assertEqual(view.aih_registros.sum(),2)
```


**Resultado:** sete testes aprovados, código de saída 0 no registro. [Log dos sete testes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) · [Log de verificação Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/verificacao_windows.txt) · [Matriz de testes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/matriz_testes.csv). Estes testes verificam os controles; não substituem a auditoria das fontes reais.

### Auditoria complementar de indicadores

**Entrada:** 13 RD e 13 LT históricos (26 DBC), [Manifesto dos 39 DBC](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/manifesto_publico.csv) e [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv). O recálculo usa listas, contadores e estatísticas sem reutilizar as funções de agregação principais; compartilha fontes e leitor DBF com o projeto.

**16 campos × 427 chaves = 6.832 comparações.** Registros, normais, prorrogações, números distintos de AIH, valor total, valor médio, leitos existentes, leitos SUS, total de dias de permanência das AIHs normais, quantidade válida e ausente, média, mediana, Q1, Q3 e razão AIH/leito SUS. Não são 6.832 indicadores distintos.

**Recálculo:** cada chave gera 16 valores em `vals`; o laço chama `conferir` para cada campo. Também compara o conjunto de chaves da fonte e do painel.

[auditar.py · linhas 129–141](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L129-L141)

```python
        for k,rows in rd.items():
            dias=[d for t,d,v,i in rows if t=="1"]
            ds=sorted(d for d in dias if d is not None)
            completo=bool(ds) and len(ds)==len(dias)
            b=leitos[k]
            sus=soma([y for x,y in b])
            vals=dict(aih_registros=len(rows),aih_normais=len(dias),aih_prorrogacao=len(rows)-len(dias),numeros_aih_distintos=len({i for t,d,v,i in rows}),valor_total_centavos=soma([v for t,d,v,i in rows]),leitos_sus=sus,leitos_existentes=soma([x for x,y in b]),dias_normais_total=soma(dias),n_permanencia_valida=len(ds),n_permanencia_ausente=len(dias)-len(ds),permanencia_media=mean(ds) if completo else None,permanencia_mediana=median(ds) if completo else None,permanencia_q1=quantil(ds,.25) if completo else None,permanencia_q3=quantil(ds,.75) if completo else None,aih_por_leito_sus=len(rows)/sus if sus else None)
            vals["valor_medio_reais"]=vals["valor_total_centavos"]/100/len(rows) if vals["valor_total_centavos"] is not None else None
            for campo,valor in vals.items():
                conferir(m,k,campo,valor)
        if set(rd)!={k for mes,k in ref if mes==m}:
            raise ValueError("Cobertura por chave divergente em "+m)
        print("Competência conferida:",m,flush=True)
```


**Comparação:** `ref` indexa o painel por competência/CNES. A função busca a célula correspondente, distingue ausência de valor numérico e compara com tolerância absoluta 1e-8, registrando referência DBF, painel e situação.

[auditar.py · linhas 76–81](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L76-L81)

```python
def conferir(m, k, campo, esperado):
    bruto = ref.get((m,k),{}).get(campo)
    obs = None if bruto in ("",None) else float(bruto)
    ok = (m,k) in ref and ((obs is None and esperado is None) or
          (obs is not None and esperado is not None and math.isclose(obs,esperado,rel_tol=0,abs_tol=1e-8)))
    valid.append(dict(competencia=m,CNES=k,indicador=campo,referencia_DBF=esperado,painel=bruto,situacao="confere" if ok else "diverge"))
```


**Saída e falhas:** escreve quatro relatórios e devolve código diferente de zero caso existam divergências ou problemas de integridade examinados.

[auditar.py · linhas 142–146](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L142-L146)

```python
for nome,rows in [("auditoria_elegibilidade_rd",rd_out),("analise_repeticoes_aih",repet),("auditoria_leitos",lt_out),("validacao_indicadores",valid)]:
    escrever(nome,rows)
falhas=sum(x["situacao"]!="confere" for x in valid)+sum(x["linhas_identicas_bytes_DBF"] for x in rd_out)+sum(x["chaves_excedentes"]+x["sus_maior_exist"] for x in lt_out)
print("Comparações:",len(valid),"Divergências ou exceções de integridade:",falhas)
sys.exit(int(bool(falhas)))
```


**Resultado:** 6.832 comparações, zero divergências ou exceções de integridade, código de saída 0. [validacao_indicadores.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/validacao_indicadores.csv) · [Log da auditoria Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria-20261126-151130.log) · [Auditoria RD](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_elegibilidade_rd.csv) · [Auditoria LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_leitos.csv) · [Repetições de AIH](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/analise_repeticoes_aih.csv).

### Rastreabilidade e integridade

**Entrada:** DBC do DATASUS; origem, competência, URL, data/hora, tamanho e SHA-256 registrados. Exemplo RDDF2506.dbc: 1.703.052 bytes; aquisição registrada em 23/11/2026 às 15h25min41s.

**Hash:** abre arquivo binário e calcula impressão digital do conteúdo. O manifesto associa hash e metadados.

[serie.py · linhas 19–21](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/serie.py#L19-L21)

```python
def hash_arquivo(path):
    with path.open("rb") as stream:
        return hashlib.file_digest(stream, "sha256").hexdigest()
```

[serie.py · linhas 54–56](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/serie.py#L54-L56)

```python
        if arquivo.exists() and hash_arquivo(tmp) != hash_arquivo(arquivo):
            raise ValueError("Destino já contém conteúdo diferente")
        r.update(bytes=tmp.stat().st_size,sha256=hash_arquivo(tmp),download=datetime.now(BRASILIA).isoformat(),status="obtido")
```


**Conferência inicial e final:** compara manifesto, fichas JSON, tamanho e hash antes de ler os dados; recalcula o hash ao final.

[analisar.py · linhas 44–58](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L44-L58)

```python
def executar():
    coleta = raiz / "coleta_df"
    manifesto = pd.read_csv(coleta / "manifesto.csv", sep=";", dtype=str)
    esperado = {(m, t, f"{t}DF{m[2:]}.dbc") for m in MESES for t in PASTAS}
    assert len(manifesto) == 39 and set(zip(manifesto.competencia, manifesto.base, manifesto.arquivo)) == esperado
    assert set(coleta.rglob("*.dbc")) == {coleta / m / nome for m, _, nome in esperado}
    hashes, mensal, chaves, painel = [], [], [], []
    for r in manifesto.itertuples():
        p = coleta / r.competencia / r.arquivo
        ficha = json.loads(Path(str(p) + ".json").read_text(encoding="utf8"))
        h = hash_arquivo(p)
        ok = h == r.sha256 == ficha["sha256"] and p.stat().st_size == int(r.bytes) and r.status == "obtido"
        hashes.append(dict(competencia=r.competencia, arquivo=r.arquivo, esperado=r.sha256, antes=h, ok=ok))
    salvar(hashes, "hashes.csv")
    assert all(r["ok"] for r in hashes)
```

[analisar.py · linhas 78–85](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L78-L85)

```python
    for r in hashes:
        r["depois"] = hash_arquivo(coleta / r["competencia"] / r["arquivo"])
        assert r["depois"] == r["antes"]
    salvar(hashes, "hashes.csv")
    salvar(mensal, "mensal.csv")
    salvar(chaves, "conservacao.csv")
    salvar(pd.concat(painel), "painel.csv")
```


**Saídas:** [Manifesto dos 39 DBC](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/manifesto_publico.csv) · [hashes.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/hashes.csv) · [Proveniência das fontes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/fontes/README.md). 39 arquivos conferidos. O hash identifica conteúdo em relação à referência; não comprova sozinho a veracidade assistencial ou a data de aquisição.

### Reprodutibilidade

**Entrada:** ZIP histórico `TCC_resultados_e_dados_202506_202606.zip`, pasta `coleta_df/` com 39 DBC, manifesto e fichas JSON, código da revisão avaliada e dependências. Os DBC não estão no GitHub público. [Procedimento de reconstrução](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/docs/reproducao.md) · [Manifesto dos 39 DBC](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/manifesto_publico.csv).

**Método:** `analisar.py .` e `especialidades.py coleta_df --saida especialidades.csv` reconstroem as saídas. O verificador confere os hashes dos originais e compara cabeçalhos, ordem e valores dos cinco CSVs com a referência publicada.

[conferir_reconstrucao.py · linhas 6–25](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/conferir_reconstrucao.py#L6-L25)

```python
pasta = Path(__file__).resolve().parent
with (pasta / "manifesto_publico.csv").open(encoding="utf-8-sig") as stream:
    for registro in csv.DictReader(stream):
        origem = pasta / "coleta_df" / registro["competencia"] / registro["arquivo"]
        with origem.open("rb") as dados:
            if hashlib.file_digest(dados, "sha256").hexdigest() != registro["sha256"]:
                raise ValueError(f"Versão de origem divergente: {origem.name}")


def ler(path):
    with path.open(encoding="utf-8-sig", newline="") as stream:
        return list(csv.reader(stream))


for nome in ("painel", "conservacao", "hashes", "especialidades", "mensal"):
    referencia = pasta.parent / ("conciliacao/dados" if nome == "mensal" else "dados")
    arquivo = nome + ".csv"
    if ler(pasta / arquivo) != ler(referencia / arquivo):
        raise ValueError(f"Reconstrução divergente: {arquivo}")
    print(f"APROVADO | {arquivo}")
```


**Saídas:** [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) · [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) · [hashes.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/hashes.csv) · [especialidades.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/especialidades.csv) · [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv).

**Resultado:** cinco tabelas aprovadas em Windows e Linux. [Reconstrução Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/reconstrucao_integral.md) · [Reconstrução Linux](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/03_comparacao.txt) · [Ambientes da reexecução](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/LEIA-ME.md) · [Quatro relatórios idênticos por SHA-256](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/comparacao_ambientes_verificada.csv). A comparação dos cinco CSVs é tabular, não exige identidade binária. Não houve reprodução por pesquisadores externos independentes; nova aquisição pode divergir.

### Cardinalidade e agregação

**Entrada:** RD com vários registros por CNES/mês; LT com várias categorias por CNES/mês; ST cadastral. A chave lógica composta é CNES + competência.

[core.py · linhas 5–11](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L5-L11)

```python
KEY = ["CNES", "competencia"]
REQUIRED = {
    "RD": ["CNES", "ANO_CMPT", "MES_CMPT", "MUNIC_MOV", "N_AIH",
           "IDENT", "ESPEC", "DIAS_PERM", "VAL_TOT"],
    "ST": ["CNES", "COMPETEN", "CODUFMUN"],
    "LT": ["CNES", "COMPETEN", "CODUFMUN", "TP_LEITO", "CODLEITO", "QT_EXIST", "QT_SUS"],
}
```


**Agregação independente:** `groupby(KEY)` agrupa a produção e os leitos separadamente. RD conta registros e calcula medidas em summary; LT soma estoques cadastrados. ST tem unicidade verificada, não é agregado e fornece correspondência cadastral da produção (não o nome exibido).

[core.py · linhas 128–142](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L128-L142)

```python
def production(rd):
    rows = []
    for keys, group in rd.groupby(KEY, dropna=False, sort=True):
        rows.append(dict(zip(KEY, keys)) | summary(group))
    return pd.DataFrame(rows, dtype=object)

def beds(lt):
    rows = []
    for keys, group in lt.groupby(KEY, dropna=False, sort=True):
        rows.append(dict(zip(KEY, keys)) | {
            "leitos_existentes": strict_sum(group.leitos_existentes),
            "leitos_sus": strict_sum(group.leitos_sus),
        })
    return pd.DataFrame(rows, dtype=object)
```


**Experimento direto:** estima cardinalidade antes de materializar. Em jun/2025, 21.120 registros → 307.232 linhas (14,547×); valor indevido R$ 546.774.647,83. Após integração correta, 32 chaves, R$ 33.972.979,19 e contagem original preservada.

[core.py · linhas 156–163](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L156-L163)

```python
def pilot(rd, st, lt):
    # Experimento propositalmente incorreto, restrito a colunas mínimas.
    # Limite de memória: estimar cardinalidade antes de materializar.
    m = rd.groupby(KEY).size().to_frame("n_rd").join(lt.groupby(KEY).size().rename("n_lt"))
    expected = int((m.n_rd * m.n_lt.fillna(1)).sum())
    if expected > 2_000_000:
        raise ValueError("Junção ingênua excede limite experimental; não materializada")
    naive = rd[KEY + ["valor_centavos"]].merge(lt[KEY], on=KEY, how="left")
```


**Evidências:** [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv) · [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) · [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv).

## Demais verificações e componentes

### Aquisição e preparação

**Entrada:** [Manifesto dos 39 DBC](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/manifesto_publico.csv) e DBC históricos. Conversão com pyreaddbc; leitura DBF, conferência de cabeçalho e assinatura dos registros físicos.

[analisar.py · linhas 24–42](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L24-L42)

```python
def ler_dbc(origem, tipo, pasta):
    dbf = pasta / (tipo + ".dbf")
    dbc2dbf(str(origem), str(dbf))
    with origem.open("rb") as arq:
        previsto = struct.unpack_from("<IHH", arq.read(32), 4)
    with dbf.open("rb") as arq:
        n, inicio, largura = struct.unpack_from("<IHH", arq.read(32), 4)
        assert previsto == (n, inicio, largura)
        arq.seek(inicio)
        # Distingue registros que coincidem apenas na projeção de campos analíticos.
        assinaturas = []
        for _ in range(n):
            linha = arq.read(largura)
            assert len(linha) == largura and linha[:1] == b" ", "Registro truncado ou excluído"
            assinaturas.append(hashlib.sha256(linha).digest())
    dados = pd.DataFrame(registros(dbf, REQUIRED[tipo]))
    dados["assinatura_registro"] = assinaturas
    return dados
```


**Padronização:** verifica campos obrigatórios, duplicação integral, código CNES, território, competência e domínios. RD forma competência por ano+mês; ST/LT usam COMPETEN. ST valida unicidade CNES/competência; LT valida grão por categoria e quantidades.

[core.py · linhas 58–104](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L58-L104)

```python
def prepare(frame, kind, competence):
    missing = set(REQUIRED[kind]) - set(frame.columns)
    if missing:
        raise ValueError(f"{kind}: campos ausentes: {sorted(missing)}")
    if frame.empty:
        raise ValueError(f"{kind}: arquivo vazio")
    if frame.duplicated().any():
        raise ValueError(f"{kind}: linhas integralmente repetidas; investigar, não excluir automaticamente")
    d = frame[REQUIRED[kind]].copy()
    d["CNES"] = code(d.CNES, 7)
    if d.CNES.eq("0000000").any():
        raise ValueError("CNES zero: investigar chave")
    if kind == "RD":
        d["competencia"] = code(d.ANO_CMPT, 4) + code(d.MES_CMPT, 2)
        d["MUNIC_MOV"] = code(d.MUNIC_MOV, 6)
        municipality = d.MUNIC_MOV
        d["N_AIH"] = code(d.N_AIH, 13)
        d["IDENT"] = code(d.IDENT, 1)
        if not d.IDENT.isin(["1", "5"]).all():
            raise ValueError("IDENT fora de 1/5: rever domínio oficial")
        d["ESPEC"] = code(d.ESPEC, 2, allow_missing=True)
        d["dias"] = integer(d.DIAS_PERM)
        d["valor_centavos"] = cents(d.VAL_TOT)
    else:
        d["competencia"] = code(d.COMPETEN, 6)
        # O layout histórico descreve char(7), mas município UF+MUNIC sem DV.
        # Aceita seis dígitos; divergência exige inspeção, não truncamento.
        d["CODUFMUN"] = code(d.CODUFMUN, 6)
        municipality = d.CODUFMUN
        if kind == "LT":
            d["TP_LEITO"] = code(d.TP_LEITO, 2)
            d["CODLEITO"] = code(d.CODLEITO, 2)
            d["leitos_existentes"] = integer(d.QT_EXIST)
            d["leitos_sus"] = integer(d.QT_SUS)
            if (d.leitos_sus > d.leitos_existentes).fillna(False).any():
                raise ValueError("LT: SUS maior que existentes; investigar registro")
            if d.duplicated(KEY + ["TP_LEITO", "CODLEITO"]).any():
                raise ValueError("LT: grão candidato repetido; investigar outras dimensões")
        elif d.duplicated(KEY).any():
            raise ValueError("ST: CNES/competência não único")
    if not d.competencia.eq(competence).all():
        raise ValueError(f"{kind}: competência interna diverge do arquivo/recorte")
    if not municipality.str.startswith("53").all():
        raise ValueError(f"{kind}: município fora do DF; investigar recorte")
    d["linha_origem"] = range(1, len(d) + 1)
    return d
```


**Saídas:** [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) · [Auditoria RD](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_elegibilidade_rd.csv) · [Auditoria LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_leitos.csv).

### Medidas financeiras, permanência e leitos

**Entrada:** RD (VAL_TOT, IDENT, DIAS_PERM, N_AIH) e LT (QT_EXIST/QT_SUS). Centavos inteiros evitam arredondamento indevido; ausência não vira zero. Permanência restringe-se a IDENT=1 e depende da completude.

[core.py · linhas 36–57](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L36-L57)

```python
def cents(series):
    """VAL_TOT em reais -> centavos inteiros; não arredonda erros silenciosamente."""
    values = []
    for value in series:
        if pd.isna(value) or str(value).strip() == "":
            values.append(pd.NA)
            continue
        try:
            d = Decimal(str(value)) * 100
        except InvalidOperation as exc:
            raise ValueError("VAL_TOT inválido") from exc
        if not d.is_finite() or d < 0 or d != d.to_integral_value():
            raise ValueError("VAL_TOT negativo/não finito/com fração menor que centavo")
        values.append(int(d))
    return pd.Series(values, index=series.index, dtype="Int64")

def strict_sum(series):
    """Ausência em qualquer parcela torna o total desconhecido, não zero."""
    if series.empty or series.isna().any():
        return None
    return int(series.sum())
```

[core.py · linhas 105–126](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L105-L126)

```python
def summary(rd):
    """Estatísticas por registro aprovado; permanência restringe IDENT=1."""
    n = len(rd)
    normal = rd.loc[rd.IDENT.eq("1"), "dias"]
    valid = normal.dropna()
    total = strict_sum(rd.valor_centavos)
    complete = len(valid) == len(normal) and len(normal) > 0
    return {
        "aih_registros": n,
        "aih_normais": int(rd.IDENT.eq("1").sum()),
        "aih_prorrogacao": int(rd.IDENT.eq("5").sum()),
        "numeros_aih_distintos": int(rd.N_AIH.nunique()),
        "valor_total_centavos": total,
        "valor_medio_reais": total / 100 / n if total is not None and n else None,
        "dias_normais_total": strict_sum(normal),
        "n_permanencia_valida": len(valid),
        "n_permanencia_ausente": int(normal.isna().sum()),
        "permanencia_media": float(valid.mean()) if complete else None,
        "permanencia_mediana": float(valid.median()) if complete else None,
        "permanencia_q1": float(valid.quantile(.25, interpolation="linear")) if complete else None,
        "permanencia_q3": float(valid.quantile(.75, interpolation="linear")) if complete else None,
    }
```


A razão AIH/leitos SUS divide registros pelo estoque mensal cadastrado positivo; não é taxa de ocupação. Zero e ausência tornam a razão indisponível.

[core.py · linhas 143–147](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L143-L147)

```python
def integrate(rd, st, lt):
    p, b = production(rd), beds(lt)
    view = p.merge(b, on=KEY, how="left", validate="one_to_one", indicator="juncao_lt")
    view = view.merge(st[KEY], on=KEY, how="left", validate="one_to_one", indicator="juncao_st")
    view["aih_por_leito_sus"] = view.aih_registros.div(view.leitos_sus.where(view.leitos_sus.gt(0)))
```


**Saídas:** [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) · [validacao_indicadores.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/validacao_indicadores.csv) · [Fichas técnicas](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/indicadores/README.md) · [Teste P2](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/testar_p2.py#L11-L48) · [Resultado P2](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/resultado_p2.txt). Região Leste out–dez/2025: 4,63; 4,45; 5,54.

### Especialidades

**Entrada:** RD, CNES/ANO_CMPT/MES_CMPT/ESPEC, e contagem por chave do painel. Contabiliza categorias e exige correspondência da contagem por chave.

[especialidades.py · linhas 45–59](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/especialidades.py#L45-L59)

```python
        for row in registros(dbf, ["CNES", "ANO_CMPT", "MES_CMPT", "ESPEC"]):
            if row["ANO_CMPT"] + row["MES_CMPT"] != mes:
                raise ValueError("Competência divergente")
            cnes = row["CNES"]
            chave = (cnes, mes)
            chaves[chave] += 1
            categorias[cnes, mes, row["ESPEC"] or "Ausente"] += 1
if chaves != referencia:
    raise ValueError("Distribuição por especialidade diverge da produção por chave")
with args.saida.open("w", newline="", encoding="utf-8-sig") as f:
    w = csv.writer(f)
    w.writerow(["CNES", "competencia", "ESPEC", "registros"])
    for k, n in sorted(categorias.items()):
        w.writerow([*k, n])
print(len(chaves), "chaves,", sum(chaves.values()), "registros,", len(categorias), "grupos")
```


**Saída:** [especialidades.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/especialidades.csv) · [Domínio ESPEC](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/dominio_espec.csv) · [Reconstrução Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/reconstrucao_integral.md). 1.222 grupos, 265.907 registros. ESPEC não é categoria de leito.

### Conciliação externa TABNET

**Entrada:** [Exportação mensal](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/sih_cnv_nidf165441138_0_247_22.csv) · [Exportação por unidade em maio](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/maio/sih_cnv_nidf201212138_0_247_22.csv) · [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv). O importador normaliza a consulta; o comparador calcula diferença local menos TABNET.

[importar_tabnet.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conciliacao/importar_tabnet.py#L1-L41)

[comparar_tabnet.py · linhas 17–32](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conciliacao/comparar_tabnet.py#L17-L32)

```python
for r in sorted(externos,key=lambda r:r["competencia"]):
    m = r["competencia"]
    valor = Decimal(r["valor_reais"].replace(",", ".")) * 100
    if valor != valor.to_integral_value() or not valor.is_finite():
        raise ValueError("Valor financeiro inválido")
    for medida,ref,obs in [
        ("aih_aprovadas",int(r["aih_aprovadas"]),int(local[m]["rd_linhas"])),
        ("valor_centavos",int(valor),int(local[m]["valor_original_centavos"]))]:
        dif = obs-ref
        linhas.append([m,medida,obs,ref,dif,abs(dif),str(100*Decimal(abs(dif))/abs(ref)) if ref else "", "coincide" if dif==0 else "investigar"])
destino=raiz / "comparacao_tabnet.csv"
with destino.open("w",encoding="utf-8-sig",newline="") as f:
    w=csv.writer(f,delimiter=";")
    w.writerow(["competencia","medida","local","tabnet","diferenca","absoluta","relativa_pct","resultado"])
    w.writerows(linhas)
print(destino)
```


**Saídas:** [comparacao_tabnet.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/comparacao_tabnet.csv) · [Metadados das exportações](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/tabnet.csv). Diferença líquida: 20 registros e R$ 45.805,79; maio/2026 21.522 vs 21.519. Causa indeterminada; conservação interna não implica equivalência externa.

### Aplicação — leitura, filtros e qualidade

**Entrada:** [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) · [nomes_consultados.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/nomes_consultados.csv) · [especialidades.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/especialidades.csv) · [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) · [comparacao_tabnet.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/comparacao_tabnet.csv) · [hashes.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/hashes.csv). Streamlit lê CSVs, pandas aplica filtros, Altair gera visualizações. Nomes são lidos de arquivo auxiliar, não extraídos do ST.

[app.py · linhas 13–21](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L13-L21)

```python
def ler(nome, separador=","):
    return ler_csv(PASTA / nome, separador)


@st.cache_data
def ler_csv(caminho, separador):
    return pd.read_csv(caminho, sep=separador, dtype={"CNES": str, "cnes": str,
                                                           "competencia": str, "ESPEC": str})
```

[app.py · linhas 35–47](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L35-L47)

```python
dados = ler("painel.csv")
nomes = ler("nomes_consultados.csv").set_index("CNES")["nome_exibicao"].to_dict()
meses = sorted(dados.competencia.unique())
inicio, fim = st.sidebar.select_slider("Período de processamento", meses,
                                       value=(meses[0], meses[-1]), format_func=mes)
unidade = st.sidebar.selectbox("Estabelecimento", ["Todos", *sorted(dados.CNES.unique())],
                               format_func=lambda c: c if c == "Todos" else
                               f"{c} · {nomes.get(c, 'Nome indisponível')}")
recorte = dados[dados.competencia.between(inicio, fim)]
if unidade != "Todos":
    recorte = recorte[recorte.CNES == unidade]

geral, unidades, qualidade = st.tabs(["Visão geral", "Estabelecimentos", "Qualidade e rastreabilidade"])
```


**Qualidade:** compara controle com recorte do painel e apresenta quantidade de chaves divergentes. A comparação TABNET é distrital no período; hashes são registros já calculados, não leitura nova dos DBC.

[app.py · linhas 110–122](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L110-L122)

```python
with qualidade:
    st.subheader("Conservação dos registros e do valor aprovado")
    chaves = ["CNES", "competencia"]
    controle = ler("conservacao.csv").rename(columns={"cnes": "CNES"})
    controle = controle[controle.competencia.between(inicio, fim)]
    if unidade != "Todos":
        controle = controle[controle.CNES == unidade]
    pares = controle.merge(recorte, on=chaves, how="outer", validate="one_to_one")
    erros = (pares.registros_antes != pares.aih_registros) | (pares.centavos_antes != pares.valor_total_centavos)
    if pares.empty:
        st.info("Sem pares estabelecimento–competência no recorte.")
    else:
        st.write(f"{len(pares)} pares estabelecimento–competência conferidos · {erros.sum()} com diferença.")
```

[app.py · linhas 154–158](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L154-L158)

```python
    with st.expander("Integridade dos arquivos de origem"):
        st.caption("Comparação dos resumos SHA-256 registrados antes e depois do processamento com o manifesto da coleta.")
        arquivos["Conferência"] = (arquivos.antes.eq(arquivos.esperado) & arquivos.depois.eq(arquivos.esperado)).map(
            {True: "Coincide", False: "Difere"})
        st.dataframe(arquivos.rename(columns={"arquivo":"Arquivo", "competencia":"Competência", "esperado":"SHA-256 do manifesto", "antes":"Antes", "depois":"Depois"}).drop(columns="ok"), hide_index=True)
```


**Demais trechos:** [Visão geral](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L48-L67) · [Estabelecimentos e download](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L68-L109) · [TABNET](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L123-L153) · [Galeria](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/galeria.md).

### Testes automatizados da aplicação

**Entrada:** CSVs publicados, controle e cenários P2. AppTest executa a aplicação e manipula filtros, comparando cartões e tabelas com referências esperadas. Não exige DBC.

[conferir_app.py · linhas 7–28](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conferir_app.py#L7-L28)

```python
app = AppTest.from_file(str(raiz / "app.py"), default_timeout=30).run()
assert not app.exception
assert [m.value for m in app.metric] == ["265.907", "R$ 469.282.753,25"]
assert len(app.dataframe[0].value) == 427
for mes in sorted(controle.competencia.unique()):
    app.select_slider[0].set_value((mes, mes)).run()
    assert not app.exception
    mensal = controle[controle.competencia == mes]
    assert int(app.metric[0].value.replace(".", "")) == mensal.registros_antes.sum()
    moeda = app.metric[1].value.removeprefix("R$ ").replace(".", "").replace(",", "")
    assert int(moeda) == mensal.centavos_antes.sum()
    assert app.dataframe[1].value.registros.sum() == mensal.registros_antes.sum()

mes = "202506"
app.select_slider[0].set_value((mes, mes)).run()
app.selectbox[0].select("0010456").run()
assert not app.exception
assert app.metric[0].value == "2.511"
assert app.metric[1].value == "R$ 7.590.382,95"
assert len(app.dataframe[0].value) == 1
assert app.dataframe[2].value.iloc[0]["TABNET"] == 21120
ausentes = set(controle.cnes) - set(controle.loc[controle.competencia == mes, "cnes"])
```


**Verificador:** executa scripts com o mesmo Python, interrompe falhas com check=True, roda unittest e refaz a conciliação em pasta temporária.

[verificar.py · linhas 11–28](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/verificar.py#L11-L28)

```python
def executar(pasta, *argumentos):
    subprocess.run([sys.executable, *argumentos], cwd=pasta, check=True)


for script in ("conferir_app.py", "testar_p2.py", "conferir_visual.py"):
    executar(raiz, script)
executar(raiz / "processamento", "-m", "unittest", "discover", "-s", "tests")
with tempfile.TemporaryDirectory() as temp:
    copia = Path(temp) / "conciliacao"
    shutil.copytree(raiz / "conciliacao", copia)
    executar(copia, "importar_tabnet.py")
    from csv import reader
    def linhas(path):
        with path.open(encoding="utf-8-sig", newline="") as arq:
            return list(reader(arq, delimiter=";"))
    if linhas(copia / "comparacao_tabnet.csv") != linhas(raiz / "dados/comparacao_tabnet.csv"):
        raise ValueError("Conciliação mensal diferente da versão avaliada.")
print("APROVADO: painel, P2, especialidades, conservação e conciliação mensal.")
```


**Saídas:** [Log de verificação Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/verificacao_windows.txt) · [Log da aplicação e TABNET](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/05_aplicacao_e_tabnet.txt) · [Resultado P2](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/resultado_p2.txt) · [Teste especialidades](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conferir_visual.py#L1-L19). Não inclui auditoria integral dos DBC, reconstrução ou acessibilidade manual.

### Desempenho e acessibilidade

**Entrada:** CSVs tratados e três processos Python AppTest. perf_counter mede duração e o código verifica cartões esperados.

[medir_desempenho_tcc.py · linhas 25–39](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/medir_desempenho_tcc.py#L25-L39)

```python
    def medir(operacao, executar, esperado):
        inicio = time.perf_counter()
        executar()
        duracao = time.perf_counter() - inicio
        observado = [m.value for m in app.metric][:2]
        sucesso = not bool(app.exception) and observado == esperado
        registros.append({'rodada': rodada, 'operacao': operacao,
                          'segundos': f'{duracao:.6f}', 'esperado': ' | '.join(esperado),
                          'observado': ' | '.join(str(x) for x in observado),
                          'situacao': 'APROVADO' if sucesso else 'FALHOU'})
        saida.write_text(json.dumps(registros, ensure_ascii=False, indent=2), encoding='utf-8')
        if not sucesso:
            raise RuntimeError(f'{operacao}: esperado {esperado!r}, observado {observado!r}; excecoes={app.exception!r}')

    medir(OPERACOES[0], app.run, ['265.907', 'R$ 469.282.753,25'])
```


**Resultados:** [Nove medições](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/desempenho/desempenho.csv) · [Método](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/desempenho/metodo.json). Medianas 1,239 s inicial; 0,044 s filtro mensal; 0,045 s unidade. Não mede renderização, rede ou carga concorrente; sem meta temporal prévia.

**Acessibilidade (inspeção manual, não teste de código):** [Relatório de inspeção](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/interface/avaliacao_acessibilidade.md) · [Captura de contraste](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/interface/inspecao_contraste.png). Seis tarefas de teclado concluídas após reteste; amostra 3,69:1 inferior a 4,5:1. Não constitui certificação.

---

## Índice de navegação completo

[Núcleo e integração](#1-fontes-preparação-e-integração) · [Conservação e regressão](#2-conservação-e-testes) · [Reprodutibilidade](#3-rastreabilidade-e-reprodutibilidade) · [Indicadores e TABNET](#4-indicadores-e-conciliação-externa) · [Aplicação](#5-aplicação-e-interface) · [Avaliação complementar](#6-avaliação-complementar)

## 1. Fontes, preparação e integração

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Aquisição — RD, ST e LT | [serie.py · aquisição](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/serie.py#L28-L75) | [Manifesto de 39 DBC](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/manifesto_publico.csv) | 13 competências (06/2025–06/2026); coleta registrada em 23/11/2026. |
| Conversão DBC → DBF | [analisar.py · leitura](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L24-L42) | [Reconstrução Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/reconstrucao_integral.md) | Conversão, conferência de cabeçalho e leitura de registros. |
| Chave composta e campos | [core.py · KEY / REQUIRED](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L5-L11) | [Tabela integrada](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | CNES + competência; 9 campos RD, 3 ST, 7 LT. |
| Padronização e validação | [core.py · prepare()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L58-L104) | [Auditoria RD](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_elegibilidade_rd.csv) · [Auditoria LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_leitos.csv) | Zeros à esquerda, competência, território, domínios e granularidade. |
| ST — unicidade cadastral | [core.py · validação ST](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L94-L103) · [Junção ST](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L143-L146) | [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | CNES/competência únicos no ST; correspondência cadastral da produção via juncao_st. Não fornece os nomes exibidos. |
| Agregação RD | [summary()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L105-L126) · [production()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L128-L133) | [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | Contagem e medidas de produção por CNES e competência. |
| Agregação LT | [beds()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L134-L142) | [Auditoria LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_leitos.csv) · [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | Soma independente de leitos existentes e SUS; ausência não é zero. |
| Cardinalidade e LEFT JOIN | [integrate()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L143-L155) | [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) · [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) | validate='one_to_one' exige chaves únicas em ambos os lados; LEFT preserva a produção. |
| Estudo-piloto — junção direta | [pilot()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L156-L178) | [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv) | Jun/2025: 21.120 registros → 307.232 linhas (14,547×); valor indevido R$ 546.774.647,83. Integração correta: 32 chaves e R$ 33.972.979,19. |


## 2. Conservação e testes

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Conversão monetária | [cents() / strict_sum()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L36-L57) | [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) | Valores em centavos inteiros; ausência não se transforma em zero. |
| Conservação global | [integrate() · verificações](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L148-L155) | [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv) | 265.907 registros e R$ 469.282.753,25 preservados. |
| Conservação por chave | [auditoria.py · conferir_chaves()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/auditoria.py#L6-L31) · [Chamada da auditoria](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L59-L77) | [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) | 427 chaves; zero diferenças. Recálculo independente das funções de agregação. |
| Regressão — suíte completa | [test_conservacao_serie.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L10-L57) | [Log detalhado — 7 testes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) · [Log Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/verificacao_windows.txt) | 7 casos aprovados; código de saída 0 no registro. |
| Erros compensados no total | [test_erros_compensados_no_total](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L11-L18) | [Log de regressão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) | R$ 10 + R$ 20 vs R$ 11 + R$ 19; total igual, auditoria detecta erro por unidade. |
| Perda e duplicação de chave | [test_unidade_perdida / test_chave_repetida](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L19-L22) | [Log de regressão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) | Exceções esperadas nos cenários sintéticos. |
| Cobertura, falha e retomada | [test_cobertura_prevista / test_falha_retomada_e_integridade](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L27-L42) | [Log de regressão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) | 39 combinações esperadas; falha e reuso simulados; alteração rejeitada. |
| Denominador zero e ausente | [test_ausente_e_zero](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L44-L57) · [Cálculo da razão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L143-L147) | [Resultado P2](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/resultado_p2.txt) · [Log de regressão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) | Razão indisponível nos dois casos; estoque zero distinto de ausente. |
| Execução automatizada integrada | [verificar.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/verificar.py#L11-L28) | [Execução Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/verificacao_windows.txt) · [Aplicação e TABNET](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/05_aplicacao_e_tabnet.txt) | Executa os testes da aplicação, P2, especialidades, regressão e comparação mensal. |


## 3. Rastreabilidade e reprodutibilidade

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| SHA-256 | [hash_arquivo()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/serie.py#L19-L21) · [Registro na coleta](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/serie.py#L54-L56) | [Manifesto](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/manifesto_publico.csv) | Impressão digital do conteúdo; não comprova validade científica nem horário por si só. |
| Integridade antes/depois | [Conferência inicial](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L44-L58) · [Conferência final](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L78-L85) | [hashes.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/hashes.csv) | 39 arquivos conferidos com os hashes esperados. |
| Reconstrução integral | [analisar.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L44-L85) · [especialidades.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/especialidades.py#L29-L59) · [conferir_reconstrucao.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/conferir_reconstrucao.py#L6-L25) | [Windows — cinco tabelas](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/reconstrucao_integral.md) · [Linux — cinco tabelas](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/03_comparacao.txt) | 39 DBC históricos; cabeçalhos, ordem e valores de cinco CSV coincidem. Não é reprodução externa independente. |
| Ambiente e revisão | [Procedimento de reprodução](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/docs/reproducao.md) | [Registro Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/registro_execucao.md) · [Ambiente Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/ambiente.json) | Windows 11, Python 3.12.10, PowerShell 5.1; revisão avaliada identificada. |
| Comparação entre ambientes | [Auditoria complementar](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L76-L146) | [Comparação SHA-256 dos relatórios](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/comparacao_ambientes_verificada.csv) | Quatro relatórios de auditoria coincidem byte a byte em Windows e Linux. |


## 4. Indicadores e conciliação externa

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Recálculo independente — indicadores | [auditar.py · comparação](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L76-L83) · [Regras e cálculos](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L101-L146) | [6.832 comparações](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/validacao_indicadores.csv) · [Log Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria-20261126-151130.log) | 427 pares × 16 campos, zero divergências; tolerância absoluta 1e-8. |
| Repetições de N_AIH | [Validação RD](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L58-L79) · [Auditoria RD](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L101-L117) | [Análise de repetições](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/analise_repeticoes_aih.csv) | 143 ocorrências excedentes por identificador dentro das competências; não excluir automaticamente. |
| Leitos cadastrados | [Validação LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L81-L96) · [Somas LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L134-L142) | [auditoria_leitos.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_leitos.csv) | 7.305 linhas LT; unicidade do grão examinado, não de camas físicas. |
| Especialidades | [especialidades.py · contagem e conferência](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/especialidades.py#L45-L59) | [especialidades.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/especialidades.csv) · [Reconstrução Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/reconstrucao_integral.md) | 1.222 grupos; 265.907 registros distribuídos, conferidos por chave. |
| Conciliação TABNET | [importar_tabnet.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conciliacao/importar_tabnet.py#L1-L41) · [comparar_tabnet.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conciliacao/comparar_tabnet.py#L13-L32) | [comparacao_tabnet.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/comparacao_tabnet.csv) · [Exportações preservadas](https://github.com/maumas201/tcc-bi-hospitais-df-final/tree/main/versao_avaliada/conciliacao/) | Diferença líquida de 20 registros e R$ 45.805,79. Causa indeterminada; conservação interna não implica equivalência externa. |
| Regras e conceitos | [Fichas técnicas](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/indicadores/README.md) | [Fundamentação e requisitos](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/metodologia/README.md) | Registros de AIH não equivalem a pacientes únicos; razão AIH/leitos SUS não equivale a ocupação. |


## 5. Aplicação e interface

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Leitura e filtros | [app.py · cache, leitura e filtros](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L13-L47) | [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) · [nomes_consultados.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/nomes_consultados.csv) | CSV agregados lidos localmente; CNES e competência tratados como texto. |
| Visão geral | [app.py · métricas e gráficos](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L48-L67) | [conferir_app.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conferir_app.py#L7-L28) · [Galeria](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/galeria.md) | Contagem e valor aprovado, série mensal conforme filtros. |
| Estabelecimentos e exportação | [app.py · unidade e download](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L68-L109) | [Exportação Região Leste](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/interface/estabelecimentos.csv) · [Resultado P2](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/resultado_p2.txt) | Ranking, leitos, razão, permanência, especialidades e CSV filtrado. |
| Cenário P2 — razão AIH/leito SUS | [testar_p2.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/testar_p2.py#L11-L48) | [resultado_p2.txt](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/resultado_p2.txt) | Região Leste out–dez/2025: 4,63; 4,45; 5,54. |
| Distribuição por especialidade | [conferir_visual.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conferir_visual.py#L1-L19) · [app.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L104-L109) | [Log da aplicação](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/05_aplicacao_e_tabnet.txt) | Cinco categorias e 1.138 registros no caso Região Leste out/2025. |
| Qualidade e rastreabilidade | [app.py · conservação](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L110-L122) · [TABNET e hashes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L123-L158) | [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) · [comparacao_tabnet.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/comparacao_tabnet.csv) · [hashes.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/hashes.csv) | Conservação no recorte; comparação TABNET distrital; exibição dos hashes registrados (não nova leitura dos DBC). |


## 6. Avaliação complementar

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Desempenho | [medir_desempenho_tcc.py · cronômetro](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/medir_desempenho_tcc.py#L20-L44) | [9 medições](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/desempenho/desempenho.csv) · [Método](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/desempenho/metodo.json) | Medianas AppTest: 1,239 s inicial; 0,044 s filtro mensal; 0,045 s unidade. Sem teste de carga, rede ou navegador. |
| Acessibilidade | [Protocolo e inspeção manual](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/interface/avaliacao_acessibilidade.md) | [Captura de contraste](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/interface/inspecao_contraste.png) | Seis tarefas de teclado concluídas após reteste; contraste amostral 3,69:1 inferior a 4,5:1. Avaliação não exaustiva. |
| Rastreabilidade metodológica | [Metodologia e requisitos](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/metodologia/README.md) | [Matriz de testes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/matriz_testes.csv) | Personas documentais hipotéticas; sem validação com usuários externos. |
| Demonstração | [Guia da aplicação](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/README.md) | [Galeria](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/galeria.md) · [Vídeo MP4](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/video/demonstracao.mp4) | Protótipo local e evidências visuais. |


## Arquivos de saída e auxiliares

| Arquivo | Granularidade / finalidade |
|---|---|
| [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | CNES × competência; tabela analítica principal. |
| [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) | CNES × competência; contagens e centavos antes/depois. |
| [especialidades.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/especialidades.csv) | CNES × competência × ESPEC; distribuição de registros. |
| [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv) | Competência; resultados da integração e da junção direta experimental. |
| [hashes.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/hashes.csv) | Arquivo de origem; SHA-256 esperado, antes e depois. |
| [comparacao_tabnet.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/comparacao_tabnet.csv) | Competência × medida; referência externa e diferenças. |
| [nomes_consultados.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/nomes_consultados.csv) | Identificação de exibição dos estabelecimentos. |
| [dominio_espec.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/dominio_espec.csv) | Códigos e descrições de especialidade. |
| [requirements.txt](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/requirements.txt) | Dependências da aplicação. |
| [requirements.txt — processamento](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/requirements.txt) | Dependências da preparação dos dados. |

## Execução local

A partir de `versao_avaliada`, com o ambiente Python já preparado:

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

```powershell
.\.venv\Scripts\python.exe verificar.py
```

O painel utiliza os CSV agregados publicados, sem depender de nova aquisição de DBC. A reconstrução integral exige a coleta histórica preservada e os requisitos do processamento. Os registros e as saídas aqui referenciados são os existentes no projeto original.

