# Metas Smart Soluções

App para apurar as metas e premiações da equipe da Smart Soluções.
O app fica no GitHub Pages e os dados ficam na planilha **Base de Metas - Smart Soluções**, na pasta *Planejamento de Metas* do Google Drive.

## Instalação (uma vez só)

### 1. Ligar a planilha ao app (Apps Script)
1. Abra a planilha **Base de Metas - Smart Soluções**.
2. Menu **Extensões > Apps Script**.
3. Apague o que estiver no editor e cole todo o conteúdo do arquivo `Code.gs`.
4. Na linha `const PIN = 'TROQUE-ESTE-PIN';` troque pelo seu PIN (ex.: `'smart4682'`). Salve (ícone de disquete).
5. Clique em **Implantar > Nova implantação**. Na engrenagem, escolha **App da Web**.
   - Executar como: **Eu**
   - Quem pode acessar: **Qualquer pessoa**
6. Clique em **Implantar**, autorize com sua conta Google (em "Avançado", clique em "Acessar projeto").
7. Copie a **URL do app da Web** (termina em `/exec`).

> Se mudar o código depois, use **Implantar > Gerenciar implantações > editar (lápis) > Nova versão**, para manter a mesma URL.

### 2. Publicar o app no GitHub
1. Entre no GitHub e clique em **New repository**. Nome: `metas-smart`. Deixe **Public** e crie.
2. Clique em **uploading an existing file**, arraste `index.html` e `README.md` e clique em **Commit changes**.
3. Vá em **Settings > Pages**. Em *Branch*, escolha `main` e `/ (root)` e clique em **Save**.
4. Em 1 a 2 minutos o app fica em `https://SEU-USUARIO.github.io/metas-smart/`.

### 3. Primeiro acesso
Abra o link do app, cole a URL do Apps Script e o PIN. Isso fica salvo no aparelho.
O PIN e a URL **não** ficam no GitHub, então o repositório pode ser público.

## Como lançar (dia a dia)
Abra a aba **Lançar**, toque no nome do vendedor e digite os valores. Aperte **Enter** para ir ao próximo campo. O prêmio e a situação (Batida, Faltou R$ ...) aparecem na mesma linha e a caixinha **Pago** fica ao lado. O botão **Próximo** passa para o vendedor seguinte. Os valores da loja toda (semanais, OS da loja, bônus de fim de semana) são digitados uma vez só em **Loja (valores gerais)**. A aba **Resumo** mostra o total de todos, o termo assinado e o pago. A aba **Controles** guarda cada venda ou instalação com data e código.

## Criar uma campanha nova (todo mês)

Tudo é feito na aba **Campanhas** da planilha. Cada linha é uma faixa de uma meta.
O jeito mais rápido: copie as linhas do ciclo anterior, cole embaixo e troque o que mudou.

| Coluna | O que colocar |
|---|---|
| ciclo | Código do ciclo, ex.: `2026-12` (o mês em que o ciclo termina) |
| ciclo_nome | Nome que aparece no app, ex.: `21/11 a 20/12/2026` |
| inicio / fim | Datas do ciclo no formato `2026-11-21` |
| secao | Grupo no app, ex.: `1. Semanais coletivas` |
| ordem | Ordem de exibição da meta |
| codigo | Identificador curto e único da meta no ciclo, ex.: `sem1`, `mes`, `tvbox` |
| meta | Nome da meta |
| periodo | Texto livre, ex.: `21/11 a 27/11` |
| escopo | `loja` (um valor para a loja toda, prêmio para cada um) ou `individual` (valor por vendedor) |
| tipo_valor | `reais`, `quantidade` ou `sim_nao` |
| faixa | Nome da faixa (Bronze, Prata, Meta...) |
| minimo | Valor ou quantidade mínima da faixa |
| premio | Prêmio em reais da faixa |
| so_quem_participou | `sim` quando só ganha quem trabalhou (ex.: bônus do fim de semana) |
| exclui_se_bateu | Código de outra meta: se o vendedor bateu aquela, não ganha esta (ex.: apoio) |
| pagamento | Quando paga |
| observacao | Regras extras |

Regras do cálculo:
- Em cada meta vale só a **maior faixa** atingida (as faixas não somam).
- Para medir o faturamento individual mês a mês nas métricas, use sempre o código **`mes`** para a meta de faturamento individual.
- Use sempre os mesmos códigos para metas parecidas (`google`, `videos`, `parcerias`, `tvbox`...), assim as métricas comparam os meses.

## Quem não trabalha no fim de semana
Nas metas de fim de semana o app mostra a coluna **Não trabalhou**. Marque para quem folgou: ele não ganha o prêmio nem o bônus de R$ 50 daquele fim de semana, e esse fim de semana não conta como meta não batida nas métricas.
Isso vale para toda meta individual cuja `secao` tenha o texto "Fim de semana". No bônus da loja, o código da meta deve ser o código da individual mais `_loja` (ex.: `fds1` e `fds1_loja`).

## Campanhas pagas por unidade
Duas colunas extras na aba **Campanhas** (`modo` e `ref`) permitem outros tipos de meta:
- `modo = unidade`: o prêmio é a quantidade lançada vezes o valor da linha (ex.: R$ 20 por Android vendido). Se `ref` tiver o código de uma meta de registro, cada unidade registrada lá anula 1 da quantidade (instalação errada).
- `modo = percentual`: o prêmio é uma porcentagem do valor da meta indicada em `ref` (ex.: `mes`). Em `minimo` vai o início de cada faixa (0, 20000, 30000) e em `premio` a porcentagem (1, 1.4, 2). A porcentagem da faixa vale sobre o valor todo.
- `modo = registro`: só guarda a quantidade, sem prêmio (ex.: instalações erradas).
- `modo = calculado`: a quantidade é a soma das metas listadas em `ref` (ex.: `ap_android,ap_iphone`) e as faixas valem normalmente (ex.: 5 ou mais aparelhos → R$ 70).

## Controle de pagamento
Em cada meta há a coluna **Pago**: marque quando o prêmio daquela meta for pago ao vendedor. A caixinha só aparece quando há prêmio. No resumo, a coluna **Pago (tudo)** marca ou desmarca todas as metas premiadas do vendedor de uma vez, e os cartões mostram **Já pago** e **Ainda não pago**. O relatório do colaborador mostra "Pago ✓" ao lado do prêmio pago.

## Vendedores
Aba **Vendedores**: para tirar alguém do app, mude `ativo` para `nao`. Para incluir, adicione uma linha.

## Onde ficam os dados
Aba **Lancamentos**: cada valor digitado no app vira uma linha (ciclo, código, vendedor, valor). Não apague essa aba, ela é o histórico usado nas métricas.

## Vendas automáticas do Bling (botão "Atualizar vendas")

O botão busca no Bling as vendas **Atendidas** de cada vendedor no ciclo e grava na meta `vendas_bling`.
O faturamento individual (`mes`) passa a ser **Vendas Bling + OS** e a comissão "Vendas + OS" usa essa mesma soma. As OS continuam digitadas à mão (`os_ind`).

**Uma vez só:**
1. Aba **Vendedores**: coluna `bling_id` com o id de cada vendedor no Bling (já preenchida).
2. No Bling: Central de Extensões > Área do Integrador > criar aplicativo. Em "Link de redirecionamento" colocar a URL do Apps Script (a que termina em `/exec`). Escopo: Pedidos de Venda (leitura). Anotar Client ID e Client Secret.
3. No Apps Script: substituir o `Code.gs` pelo novo (conferir o PIN na linha 11), depois **Configurações do projeto > Propriedades do script** e criar `BLING_CLIENT_ID` e `BLING_CLIENT_SECRET`.
4. **Implantar > Gerenciar implantações > editar > Nova versão > Implantar** (a URL continua a mesma).
5. Abrir no navegador: `https://www.bling.com.br/Api/v3/oauth/authorize?response_type=code&client_id=SEU_CLIENT_ID&state=smart` e clicar em Autorizar. Aparece "Bling conectado".

**Dia a dia:** Lançar > botão **Atualizar vendas (Bling)**. No ciclo em andamento a busca vai até hoje. A situação contada é a 9 (Atendido); para mudar, crie a propriedade `BLING_SITUACAO`.

**Novo ciclo:** copie as linhas `vendas_bling`, `mes` (modo `calculado`, ref `vendas_bling,os_ind`) e `comissao_vos` (ref `vendas_bling,os_ind`) para o novo ciclo.
