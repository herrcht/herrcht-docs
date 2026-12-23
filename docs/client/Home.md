# Bem-vindo ao Herrcht

**Herrcht** é um jogo de estratégia e gestão espacial *open source* e federado. Cada servidor (instância) funciona de forma independente, permitindo que comunidades hospedem seus próprios universos com regras, velocidades e configurações próprias.

---

## Como Funciona a Economia Planetária

A simulação econômica de cada colônia opera de forma **contínua em tempo real** (ajustada pelo multiplicador de aceleração configurado no servidor).

### Recursos Planetários
Cada planeta armazena e movimenta quatro recursos físicos essenciais, limitados pela capacidade conjunta dos seus **Armazéns** e do **Centro Administrativo**:

| Recurso | Como é Produzido | Como é Consumido |
| :--- | :--- | :--- |
| **Água (`WATER`)** | Estação de Tratamento de Água | Consumo contínuo da população (`0,05/hab/h`), Fazendas Hidropônicas e Mercados |
| **Comida (`FOOD`)** | Fazenda Hidropônica | Consumo contínuo da população (`0,05/hab/h`) e Mercados |
| **Minérios (`MINERALS`)** | Complexo de Mineração | Fábricas de Materiais, Indústrias e melhorias estruturais |
| **Materiais de Construção (`CONSTRUCTION_MATERIALS`)** | Fábrica de Materiais | Construção e melhoria de todas as estruturas |

### Créditos, População e Moral
* **Créditos:** Moeda global da civilização, gerada pelos trabalhadores empregados no **Centro Administrativo**, **Mercado** e **Indústria**, ponderada pela **Moral** e reduzida pela **Corrupção** do planeta.
* **População:** Cresce automaticamente quando há **Comida**, **Água** e espaço disponível em **Habitações**. Caso falte comida ou água, a população entra em declínio gradual.
* **Moral:** Varia de `0%` a `100%` com base no abastecimento de água e comida, balanço energético positivo e taxa de emprego.

### Balanço Energético
Todas as instalações (exceto a Usina de Energia) consomem eletricidade. Se o consumo ultrapassar a geração total, a eficiência produtiva da colônia sofre penalidade proporcional (podendo cair até `25%`) e a moral diminui.

---

## Catálogo de Estruturas

* [Centro Administrativo](Administrative-Center) — Coordenação da colônia, vagas iniciais e velocidade de obra.
* [Habitação](Housing) — Expansão da capacidade populacional.
* [Usina de Energia](Power-Plant) — Geração elétrica para manter 100% de eficiência.
* [Estação de Tratamento de Água](Water-Treatment-Plant) — Extração e purificação de água potável.
* [Fazenda Hidropônica](Hydroponic-Farm) — Produção de alimentos para a população.
* [Complexo de Mineração](Mining-Complex) — Extração de minérios brutos.
* [Fábrica de Materiais](Material-Factory) — Refino de minérios em materiais de construção.
* [Armazém](Warehouse) — Ampliação do limite máximo de estocagem.
* [Mercado](Market) — Comércio local e geração de créditos.
* [Indústria](Industry) — Empregos industriais de alta produtividade.

---

## Quer Criar Seu Próprio Servidor?

O ecossistema Herrcht permite que qualquer pessoa hospede sua própria instância e a registre no diretório público.  
Para instruções de instalação, configuração de ambiente, variáveis e administração do backend, acesse a documentação oficial do servidor:

👉 **[Documentação de Instalação e Administração — Herrcht Server Wiki](https://github.com/herrcht/herrcht-server/wiki)**