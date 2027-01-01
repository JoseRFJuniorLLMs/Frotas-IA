# Frotas-IA — Gestão de Veículos e Máquinas

Sistema da **Prefeitura Digital de Eirunepé** (catálogo de sistemas municipais).

**Status:** documentação inicial — sem código, sem implantação, sem alegação de validação com a Prefeitura.

> **Implementação futura por outra IA após validação de escopo.** Este repositório nasce documental: especificação conceitual e funcional para orientar a implementação posterior. Não contém código de produção.

## Objetivo

administrar veículos, embarcações, máquinas, condutores, abastecimento e manutenção.

## Problema que resolve

custos pouco transparentes, manutenção reativa, controles em papel e dificuldade de comprovar uso e deslocamentos.

## Público-alvo

Administração, Transportes, Saúde, Educação, Obras e demais unidades com frota.

## Módulos e funcionalidades

- cadastro de veículos, embarcações e máquinas;
- condutores, habilitações e autorizações;
- agenda e solicitação de uso;
- diário de bordo e registro de viagens;
- abastecimento, quilometragem/horímetro;
- manutenção preventiva e corretiva;
- pneus, peças, seguros e documentação;
- custos por veículo, rota e secretaria;

## IA aplicável

previsão de manutenção, detecção de consumo fora do padrão e otimização de rotas.

## Integrações previstas

Almoxarifado-IA, Compras-IA, Contratos-IA e Protocolo-IA.

## Indicadores

a definir na validação de escopo (candidatos: tempo de atendimento, pendências por tipo, volume processado e satisfação do usuário).

## Princípios comuns

- **Segurança:** autenticação forte, autorização por perfil e princípio do menor privilégio.
- **LGPD:** finalidade, minimização, controle de acesso, retenção e rastreabilidade de dados pessoais.
- **Auditoria:** registro de ações administrativas relevantes, autoria, data/hora e histórico de alterações.
- **Interoperabilidade:** APIs documentadas e integração por padrões abertos sempre que possível.
- **Operação municipal:** suporte a conectividade limitada, contingência e sincronização quando aplicável.
- **IA responsável:** IA como apoio à classificação, busca, extração e elaboração de minutas; decisões administrativas permanecem sob responsabilidade de agentes públicos.
- **Acessibilidade:** interfaces responsivas, linguagem clara e compatibilidade com tecnologias assistivas.

## Dependências e decisões antes de implementar

- Levantar sistemas já utilizados pela Prefeitura e contratos vigentes.
- Confirmar competências, fluxos, legislação municipal e responsáveis por cada processo.
- Definir quais módulos existentes serão ampliados, evitando duplicar funcionalidades do PIGP/SIAFIC-IA, Compras-IA, EscolaIA e SaúdeIA.
- Identificar integrações oficiais disponíveis e condições de acesso.
- Elaborar matriz de dados pessoais, bases legais, perfis de acesso e retenção.
- Definir requisitos de hospedagem, conectividade, suporte, continuidade e recuperação.
- Validar escopo, orçamento, contratação e critérios de aceite com a Administração.

## Documentação

- [Visão geral](docs/visao-geral.md)
- [Requisitos funcionais](docs/requisitos-funcionais.md)
- [Requisitos não funcionais](docs/requisitos-nao-funcionais.md)
- [Arquitetura proposta](docs/arquitetura-proposta.md)
- [Modelo de dados conceitual](docs/modelo-de-dados-conceitual.md)
- [Segurança, LGPD e auditoria](docs/seguranca-lgpd-auditoria.md)
- [Integrações](docs/integracoes.md)
- [Roadmap](docs/roadmap.md)

## Limites

Proposta conceitual. Não afirma que o sistema já existe, que foi contratado ou que atende a requisitos legais específicos de Eirunepé. Regras de negócio, legislação, integrações, custos e cronogramas dependem de levantamento e validação formal. Não substitui estudo técnico preliminar, termo de referência, análise jurídica, avaliação de impacto à proteção de dados ou processo de contratação pública.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
