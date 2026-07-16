# Simulador de PPC — Direito / Santa Rita-UFPB

Ferramenta interativa para simular e comparar cenários de matriz curricular do curso de
Direito (Campus Santa Rita/CCJ-UFPB), no contexto da reforma em discussão no NDE.

**Acesse:** https://SEU-USUARIO.github.io/simulador-ppc-direito/
<!-- troque o link acima pelo endereço real depois de ativar o GitHub Pages -->

---

## O que faz

- Reúne várias **propostas de matriz** em abas, calculando automaticamente:
  - **Carga horária total** e **CH por período**;
  - **CH por eixo/natureza** (Geral, Técnica, Extensão, Prática, Optativa, AOC, AC);
  - **Proporções** (extensão, prática, optativas, obrigatórias), com destaque para a
    faixa de **extensão 10–15%** (Res. CONSEPE 02/2022).
- Permite **editar tudo ao vivo**: nome, natureza, período e carga horária de cada
  componente, além de adicionar/remover componentes e criar novas propostas.

### Propostas incluídas

1. **PPC Vigente 2019** — matriz atual (referência).
2. **Nova Proposta Hugo — com AOC** — Prática Jurídica, Metodologia, Pesquisa e TCC
   integralizados como **Atividade de Orientação Coletiva (AOC)**.
3. **Proposta Comissão de Professores** (Danielle, Adriano, Rinaldo, Ana Paula e Duína).
4. **Nova Proposta Hugo — sem AOC** — os mesmos componentes como disciplinas regulares.

> **Sobre a AOC:** a modalidade *Atividade de Orientação Coletiva* apoia-se nos arts. 31,
> 49 e 50 do Regulamento Geral da Graduação (Res. 29/2020/CONSEPE-UFPB). O TCC segue
> obrigatório por força das DCN (Res. CNE/CES 5/2018), aqui apenas *cadastrado na
> modalidade atividade* — não deixa de existir como componente.

## Como usar

- **Trocar de proposta:** clique nas abas no topo.
- **Editar:** altere qualquer campo direto na matriz; os totais recalculam sozinhos.
- **Salvar/compartilhar cenários:** use **Exportar** (baixa um `.json`) e **Importar**
  (carrega um `.json`) para trocar cenários com colegas.
- **Imprimir/PDF:** botão **Imprimir/PDF**.
- **Restaurar:** volta aos dados originais publicados, descartando alterações locais.

## Observações importantes

- As edições de cada pessoa ficam **salvas apenas no próprio navegador** (localStorage);
  **não há sincronização** entre usuários. Para consolidar mudanças, usem Exportar/Importar.
- Se abrir e vir uma versão antiga, clique em **Restaurar** para carregar os dados atuais.
- Componentes marcados como **"sem período"** funcionam como banco/rascunho e **não entram**
  nas somas; a **Creditação (C)** entra no total e nos eixos.

---

*Uso interno para trabalho do NDE. As cargas horárias e a classificação por natureza são
hipóteses de trabalho e não constituem versão oficial do PPC.*
