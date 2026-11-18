<div align="center">

<img src="docs/panic.svg" alt="Claude em pânico segurando uma placa de pare" width="168" height="90">

# limits-left

**Quanto ainda resta dos seus limites do Claude Code, sempre à vista no rodapé do prompt.**

Um mod para o [Claude Code](https://claude.com/claude-code) que mostra o que sobra das janelas de 5 horas e de 7 dias,
acompanha o seu ritmo de consumo e avisa antes de você ficar sem cota.

</div>

---

## O que ele faz

- **Mostra o que resta, não o que foi gasto.** No rodapé do prompt, ao lado do seletor de modelo, o que resta da janela de 5 horas, em cinza, e da semanal: `61%  34%`, e ao lado um botão `+` que abre a tabela.
- **Guarda o histórico de consumo.** Uma amostra por minuto de cada janela, compartilhada entre todas as suas sessões e mantida entre reinícios.
- **Calcula o seu ritmo.** Quanto você usou nos últimos 15 minutos, 30 minutos, na última hora, no seu horário de trabalho de hoje e nas últimas 24 horas, em pontos da janela e em tokens, e se nesse ritmo a cota acaba antes do reset.
- **Estima a casa decimal.** As leituras chegam em pontos inteiros; o mod conta os tokens dos seus turnos para estimar onde você está dentro do ponto atual (`~66.4%`).
- **Avisa quando o ritmo está alto demais.** O número da janela em risco fica vermelho, e o Claude em pânico aparece junto da tabela. Na leitura em que a janela passa do ritmo, um aviso diz qual foi e em quanto tempo ela esgota: notificação do sistema no terminal, toast no app desktop.

<div align="center">

<img src="docs/table.svg" alt="Tabela das duas janelas: 5h com cerca de 40,4% usado e reinício em 51 minutos, 7d com cerca de 66,4% e reinício em 18h51; o consumo de cada período em pontos de cada janela, com os tokens e o custo da conta; no ritmo atual, em verde, a 5h duraria cerca de 6h55 e a semanal cerca de 3 dias e 4 horas" width="498">

</div>

## Instalação

### Pelo marketplace

Num terminal com o Claude Code aberto:

```
/plugin install limits-left --marketplace imgidedin/claude-mod-limits-left
```

Responda `y` para adicionar o marketplace e escolha o escopo de usuário. O mod passa a valer na hora, e em toda sessão iniciada depois, incluindo as do app desktop.

> O comando `/plugin` só existe no terminal. No app desktop, instale pelo terminal uma vez ou use o modo manual abaixo.

### Manual

```bash
git clone https://github.com/imgidedin/claude-mod-limits-left.git ~/.claude/mods/limits-left
```

Depois aponte o Claude Code para a pasta em `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_PLUGIN_DIRS": "~/.claude/mods/limits-left"
  }
}
```

Se a variável já existir, acrescente a pasta em vez de substituir. O separador é `:` no macOS e no Linux e `;` no Windows. Abra uma sessão nova para carregar. Para atualizar, rode `git pull` na pasta.

### Requisitos

- Claude Code com suporte a mods (function hooks). Testado na versão 2.1.293.
- Um plano por assinatura. Sem os limites de 5 horas e de 7 dias na conta, o mod não tem o que mostrar e fica invisível.

## Como usar

| Onde | O que aparece |
| --- | --- |
| Rodapé do prompt | `61%  34%`: o que resta das janelas de 5 horas (em cinza) e de 7 dias. Em vermelho a que passar do ritmo. |
| Clique no `+` | Abre a tabela das duas janelas acima do prompt. Clique de novo para fechar. |
| `/limits` | Abre e fecha a mesma tabela pelo teclado. |

No terminal, o rodapé é uma linha de texto (`61% · 34%`, a de 5 horas mais apagada e a que passar do ritmo em vermelho) e a tabela, em texto, abre com `/limits`.

### O que a tabela mostra

- **Cabeçalho:** uma coluna por janela (`5h`, `7d`) com o percentual já usado; abaixo, quanto falta para reiniciar, e a linha que separa o cabeçalho dos períodos é a barra de progresso de cada coluna. Um `~` na frente marca uma estimativa. Uma janela que deixa de chegar nas leituras some da tabela e do rodapé quando passa o reset dela, como a de 5 horas nos planos que não a têm mais.
- **`15m`, `30m` e `1h`:** os últimos 15 minutos, 30 minutos e a última hora: quantos pontos percentuais de cada janela foram consumidos em cada período, e nas colunas **Tokens** e **Custo** o que os seus turnos gastaram nele, que vale para a conta toda. Um traço (`–`) significa que o histórico ainda não cobre aquele período, e `<1%` que houve tokens mas a leitura ainda não virou um ponto. Numa área estreita, as colunas de tokens e custo saem e ficam os percentuais.
- **Custo:** quanto as chamadas daquele período custariam pela tabela de preços da API, o mesmo valor que o `/cost` e a status line somam. Numa assinatura (Pro, Max) não é o que você paga, mas dá a medida do quanto usou. Conta a partir do momento em que o mod começa a acompanhar cada sessão.
- **No ritmo atual (semanal):** a previsão aprende o seu padrão de uso. O mod guarda quanto você gasta em cada hora das últimas 4 semanas, separa dias úteis e fim de semana e, a partir de 1 dia de histórico, simula hora a hora até o reset: o ritmo da última hora pesa nas próximas horas e o seu padrão no resto. Assim noites e fins de semana parados não viram consumo. Com o servidor de sincronização, as horas de todas as máquinas entram no mesmo perfil. Antes de 1 dia de histórico, vale o ritmo simples.
- **`8h–18h` e `24h`:** só na semanal (a de 5 horas reinicia no meio desses períodos e mostra `–`), o mesmo para o seu horário de trabalho de hoje (até agora, ou o de ontem antes de ele começar) e para o último dia. O horário é a opção `workHours`, `8-18` por padrão; escreva `9-17` ou `08:30-17:45` para mudar, com `claude plugin configure limits-left@claude-mod-limits-left`.
- **`7d`:** a semana do limite até agora, desde o último reset da semanal: o percentual da própria leitura e os tokens e o custo de todas as máquinas. Valores com `≥` são um mínimo, porque parte da semana é de antes de o mod guardar tokens e custo por hora.
- **No ritmo atual:** quanto o que resta duraria nesse ritmo: em verde se aguenta até o reset, em vermelho se acaba antes.

### Quando o aviso aparece

| Janela | Condição |
| --- | --- |
| 5 horas | No ritmo atual, a cota acaba **mais de 30 minutos antes** do reset. |
| 7 dias | No seu padrão de uso aprendido, a cota acaba antes do reset. Antes de 1 dia de histórico por hora: o ritmo atual passa de **15 pontos por dia** *e* a cota acaba antes do reset. |

## Como funciona

A cada resposta do modelo, o Claude Code informa quanto de cada janela já foi usado. O mod registra essa leitura com a hora, mantém a última hora de histórico da janela de 5 horas e o último dia da semanal, e calcula tudo a partir daí.

- **Ritmo:** o consumo da última hora na janela de 5 horas e das últimas 24 horas na semanal, ou do histórico que existir. Quando o mod já sabe quantos tokens cabem em um ponto, o ritmo vem da contagem de tokens, que anda a cada turno; antes disso, vem das leituras.
- **Mínimo para prever:** 30 minutos de histórico. Um único ponto virando em menos de uma hora também não basta, porque diz quando o ponto virou e não a que velocidade a janela anda. Até lá o cartão mostra `coletando dados`.
- **Intervalos sem leitura:** se o Claude Code ficou fechado, o consumo do intervalo é distribuído por interpolação entre as leituras de antes e de depois.
- **Reset da janela:** quando o percentual usado cai, o histórico daquela janela recomeça do zero.
- **Onde fica guardado:** no armazenamento do próprio mod, dentro da pasta de configuração do Claude Code. Nada sai da sua máquina; o mod não faz nenhuma chamada de rede.

### A estimativa entre dois pontos

As leituras chegam em pontos inteiros, então sozinhas elas não dizem quanto você gastou enquanto o número não vira. Para preencher esse intervalo, o mod soma os tokens de cada turno, incluindo os de subagentes, numa contagem compartilhada entre as sessões.

- **Calibração:** cada vez que a leitura de uma janela sobe um ponto, o mod mede quantos tokens couberam naquele ponto. A estimativa só aparece depois de ele presenciar um ponto inteiro, do começo ao fim.
- **Peso dos tokens:** para o percentual, cada tipo de token pesa conforme o preço: saída 5×, escrita de cache 1,25× e leitura de cache 0,1×, em relação à entrada. A diferença de preço entre modelos não entra na conta.
- **Tokens exibidos:** entrada, saída e escrita de cache. A leitura de cache fica de fora, porque cada passo relê a conversa inteira e o número deixaria de dizer algo.
- **Limite do erro:** a estimativa nunca passa de 0,9 dentro do ponto atual e é corrigida a cada virada. Uso fora das sessões com o mod (o chat do claude.ai, outras máquinas) não é contado, e faz o ponto virar antes do previsto.

Na janela de 7 dias o ritmo é medido sobre um dia inteiro, então o aviso semanal leva algumas horas para reagir a um pico de uso. Ele exige também que a cota acabe antes do reset.

## Sincronizar várias máquinas

Cada máquina só enxerga o uso das próprias sessões. Com um servidor de sincronização, as máquinas (casa e trabalho, por exemplo) juntam a contagem de tokens e o histórico das leituras, e o peso de um ponto, a estimativa dentro do ponto e o ritmo passam a contar o uso de todas.

O mod envia a cada 5 minutos só números: as leituras das janelas, com horário, e a contagem de tokens por minuto. Nenhum conteúdo de conversa sai da máquina. Sem servidor configurado, ou com ele fora do ar, tudo segue funcionando só local.

### O servidor

Fica em [`server/`](server/): um container Node sem dependências que guarda tudo num arquivo JSON num volume.

No Portainer: **Stacks › Add stack › Repository**, com este repositório e o caminho `server/compose.yaml`. Em **Environment variables**, defina `TOKEN` com uma chave longa e aleatória (16 caracteres no mínimo), por exemplo a saída de `openssl rand -hex 32`, e `NPM_NETWORK` com a rede Docker do seu proxy reverso. O serviço não publica porta: o proxy chega nele como `limits-left-sync:8080` por essa rede.

Coloque-o atrás de HTTPS: a chave vai no cabeçalho de cada requisição.

### Em cada máquina

Num terminal, troque o endereço pelo do seu servidor, rode o comando e cole a chave (a mesma do `TOKEN`) quando ele parar esperando; ela não aparece na tela nem fica no histórico:

```bash
read -rs TOKEN && printf '{"syncUrl":"https://limits.seudominio.com","syncToken":"%s"}' "$TOKEN" | claude plugin configure limits-left@claude-mod-limits-left --values-stdin; unset TOKEN
```

`claude plugin configure limits-left@claude-mod-limits-left` sem argumentos mostra o que está configurado. Reinicie as sessões depois de configurar.

## Limitações conhecidas

Mods são uma API em acesso antecipado do Claude Code e podem mudar entre versões. No app desktop, hoje:

- O rodapé do prompt desenha apenas texto e botões. Por isso os ícones são caracteres, e não SVG, e a tabela abre acima do prompt em vez de flutuar sobre a interface.
- O estilo dos botões do rodapé (altura, borda, padding vertical) é definido pelo app e não acompanha exatamente o seletor de modelo ao lado.
- O ícone do calendário pode aparecer colorido, dependendo da fonte do sistema.

## Desenvolvimento

```bash
claude plugin validate .
```

```bash
claude plugin test .
```

O código fica em [`hooks/register.tsx`](hooks/register.tsx), os testes em [`hooks/register.test.ts`](hooks/register.test.ts) e o contrato de estado em [`types/index.d.ts`](types/index.d.ts). As imagens deste README em `docs/` são geradas pelo próprio mod.

## Licença

[MIT](LICENSE) © 2026 Gidedin
