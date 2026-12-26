<div align="center">

# Monitor de Automações

**Robôs UiPath e scripts Python num painel só: o que roda agora, o que falhou e o que vem na fila.**

Painel para o time que cuida de uma operação de RPA acompanhar tudo de um lugar, inclusive na TV da sala.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![UiPath](https://img.shields.io/badge/UiPath-FA4616?style=flat-square&logo=uipath&logoColor=white)
![Python](https://img.shields.io/badge/scripts-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Fase](https://img.shields.io/badge/fase-telas_para_validar-f59e0b?style=flat-square)

</div>

<p align="center">
  <img src=".github/imagens/painel-escuro.jpg" alt="Painel no tema escuro: fila de execuções à esquerda, as 6 máquinas virtuais e o que roda em cada uma no centro, e os alertas de ação manual à direita" width="92%">
</p>

> [!NOTE]
> **Fase atual: telas prontas para validar, com dados fictícios** (44 automações e 30 dias de histórico, gerados no navegador). Ainda não há servidor nem leitura de dados reais.

## O que mostra

- **Agora**: o que está rodando, em qual máquina, em que etapa e quanto falta, com aviso quando passa muito do tempo normal.
- **Ação manual**: o que falhou, atrasou ou terminou com itens para tratar, com o motivo e o atalho para o log.
- **Fila**: o que espera robô livre e o que vem na agenda, com ações (assumir, ignorar, atender agora, agendar, comentar).
- **Histórico** e log de cada execução.
- **Indicadores**: taxa de sucesso, tempo médio, itens processados e horas poupadas, com resumos prontos para a gestão (copiar ou imprimir).
- **Modo TV**: o painel em tela cheia, para ler de longe.

O monitor só observa logs e banco. A única coisa em que ele age é a fila, e só quando alguém escolhe uma ação.

<table>
  <tr>
    <td width="50%"><img src=".github/imagens/painel-claro.jpg" alt="O mesmo painel no tema claro"></td>
    <td width="50%"><img src=".github/imagens/modo-tv.jpg" alt="Modo TV: fila, máquinas e alertas em letras grandes, com o relógio no canto"></td>
  </tr>
  <tr>
    <td align="center"><sub>Tema claro, seguindo o manual da marca</sub></td>
    <td align="center"><sub>Modo TV, para a sala do time</sub></td>
  </tr>
</table>

## Como iniciar

Precisa só de **Python 3** (ou qualquer servidor de arquivos estáticos) e de um **navegador atual**: Chrome ou Edge 111+, Firefox 113+, Safari 16.4+.

```bash
cd web
python3 -m http.server 8001
```

Depois abra <http://localhost:8001/>. Acrescente `#/tv` no fim do endereço para o modo TV.

Para outras pessoas da rede acessarem, troque `localhost` pelo nome ou IP da máquina. Abrir o `index.html` direto do disco, sem servidor, pode impedir o carregamento das fontes.

Não tem `npm`, framework nem build: é HTML, CSS e JavaScript puro. As fontes (Exo 2 e Nunito) estão no próprio projeto, então funciona sem internet.

<details>
<summary><b>O que tem em cada tela</b></summary>

<br>

- **Painel**: Fila (com ações em quem aguarda robô) | Agora (as 6 VMs e o que roda em cada uma) | Necessária ação manual (com o Reconhecer e o atalho para o log completo). No pé, as últimas finalizadas.
- **Automações**: lista e detalhe, com o histórico de execuções; cada execução abre com todos os dados e o log.
- **Indicadores**: gráficos e resumos executivos (operação do dia, semana para a gestão, por área, conferência previsto × realizado, falhas e tratativas), para copiar ou imprimir.
- **Modo TV**: o painel em tela cheia, para ler de longe.
- Tema claro (manual da marca) e escuro (sala de operação), trocados no botão de sol/lua.

</details>

<details>
<summary><b>Estrutura</b></summary>

<br>

```
web/
  index.html          a página do monitor
  css/base.css        estrutura, estados e responsivo
  css/tema.css        temas claro e escuro
  js/monitor.js       telas, rotas e interações
  js/dados-demo.js    dados fictícios (o formato deles é o contrato da futura API)
                      e a simulação do que o servidor vai fazer (VMs andando, ações na fila)
  assets/fontes/      fontes, servidas localmente
arquivo/
  prototipos-de-layout/   as 6 versões de layout que levaram ao desenho atual (só histórico)
```

</details>

<details>
<summary><b>Como chegamos aqui</b></summary>

<br>

Foram feitas 6 versões de layout, da que segue o manual da marca à risca até a que usa só o mínimo. O time gostou do visual da V1 (claro) e da V4 (escuro), mas não da organização, e mandou um rascunho próprio, que virou a V6. Em 15/11/2026 a V6 foi escolhida como base e virou o monitor. As versões antigas estão em `arquivo/prototipos-de-layout/`.

</details>

## Próximos passos

- [ ] Servidor na porta 8001:
  - [ ] ler o banco do UiPath Orchestrator e os logs dos scripts Python;
  - [ ] aplicar no servidor as regras de alerta: falha, atraso em relação à agenda, duração muito acima do normal e itens enviados para tratamento manual;
  - [ ] receber as ações da fila com login e registro de quem fez;
  - [ ] entregar os dados no mesmo formato de `dados-demo.js`.
- [ ] Colocar o logo oficial (versões positiva e negativa) em `web/assets/marca/`.

## Licença

Em definição.

---

<div align="center">
<sub>Feito por <a href="https://arsystems.com.br"><b>A.R Systems</b></a> · automações e sistemas sob medida</sub>
</div>
