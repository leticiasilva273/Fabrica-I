# Modelo de Classes — HERA

## Visão geral

O modelo de classes do HERA cobre o domínio de gestão de hospedagens em três grupos: `Usuario` e suas especializações `Cliente` e `Proprietário`; `Hospedagem` com suas partes `Foto` e `Disponibilidade`; e `Endereço`, usado por `Usuario` e por `Hospedagem`. O proprietário cadastra hospedagens e controla a disponibilidade; o cliente pesquisa, reserva, cancela e avalia. No diagrama, uma linha horizontal separa o grupo de usuários do grupo de hospedagens. Este documento descreve apenas o que está no diagrama; o que falta aparece nas seções finais.

Convenção de visibilidade: `+` = público, `-` = privado. Onde o diagrama não traz tipo de retorno ou parâmetros de uma operação, consta "não especificado no diagrama".

## Classes

### `Usuario`

**Descrição:** Classe base de quem acessa o sistema. Concentra os dados pessoais e as operações comuns de acesso.

**Atributos:**

| Nome | Tipo | Visibilidade | Descrição |
|---|---|---|---|
| `nome` | `string` | público | Nome do usuário. |
| `cpf` | `string` | público | CPF do usuário. |
| `email` | `string` | público | E-mail do usuário. |
| `telefone` | `string` | público | Telefone do usuário. |
| `tipo` | `string` (CLIENTE ou PROPRIETARIO) | público | Perfil do usuário no sistema. |

**Operações:**

| Assinatura | Visibilidade | Descrição |
|---|---|---|
| `cadastrar ()` | público | Registra o usuário no sistema. Parâmetros e retorno: não especificado no diagrama. |
| `autenticar()` | público | Autentica o usuário. Parâmetros e retorno: não especificado no diagrama. |
| `atualizar dados()` | público | Atualiza os dados do usuário. Parâmetros e retorno: não especificado no diagrama. |

### `Cliente`

**Descrição:** Especialização de `Usuario` que busca e reserva hospedagens. Acrescenta a data de nascimento e as operações do lado do hóspede.

**Atributos:**

| Nome | Tipo | Visibilidade | Descrição |
|---|---|---|---|
| `data nascimento` | `date` | privado | Data de nascimento do cliente. |

**Operações:**

| Assinatura | Visibilidade | Descrição |
|---|---|---|
| `pesquisar hospedagem ()` | público | Busca hospedagens. Critérios e retorno: não especificado no diagrama. |
| `reservar hospedagem()` | público | Reserva uma hospedagem. Parâmetros e retorno: não especificado no diagrama. |
| `cancelar reserva()` | público | Cancela uma reserva. Parâmetros e retorno: não especificado no diagrama. |
| `avaliar hospedagem()` | público | Registra uma avaliação de hospedagem. Onde a avaliação é guardada: não especificado no diagrama. |

### `Proprietário`

**Descrição:** Especialização de `Usuario` que oferece hospedagens. Administra hospedagens, disponibilidade, reservas e cupons.

**Atributos:** nenhum atributo próprio no diagrama.

**Operações:**

| Assinatura | Visibilidade | Descrição |
|---|---|---|
| `cadastrar hospedagem()` | público | Cadastra uma hospedagem. Parâmetros e retorno: não especificado no diagrama. |
| `informar disponibilidade()` | público | Informa os períodos disponíveis de uma hospedagem. Parâmetros e retorno: não especificado no diagrama. |
| `atualizar status reserva()` | público | Altera o status de uma reserva. Valores possíveis do status: não especificado no diagrama. |
| `bloquear periodo()` | público | Bloqueia um período de uma hospedagem. Parâmetros e retorno: não especificado no diagrama. |
| `gerenciar cupons()` | público | Gerencia cupons. A classe de cupom não existe no diagrama. |

### `Endereço`

**Descrição:** Localização de um `Usuario` ou de uma `Hospedagem`. O diagrama desenha `Endereço` duas vezes, com os mesmos atributos, uma ligada a cada classe; este documento a trata como uma única classe.

**Atributos:**

| Nome | Tipo | Visibilidade | Descrição |
|---|---|---|---|
| `cep` | `string` | privado | CEP do endereço. |
| `cidade` | `string` | privado | Cidade. |
| `estado` | `string` | privado | Estado. |
| `bairro` | `string` | privado | Bairro. |
| `numero` | `string` | privado | Número do imóvel. |

**Operações:** nenhuma no diagrama.

### `Hospedagem`

**Descrição:** Imóvel ou acomodação oferecida por um `Proprietário`. É a classe central do grupo de hospedagens e agrega fotos e períodos de disponibilidade.

**Atributos:**

| Nome | Tipo | Visibilidade | Descrição |
|---|---|---|---|
| `titulo` | `string` | privado | Título do anúncio. |
| `descrição` | `string` | privado | Texto descritivo da hospedagem. |
| `características` | `string` | privado | Características da hospedagem, em texto único. |
| `regras` | `string` | privado | Regras da hospedagem. |

**Operações:**

| Assinatura | Visibilidade | Descrição |
|---|---|---|
| `status disponibilidade ()` | público | Informa o status de disponibilidade da hospedagem. Retorno: não especificado no diagrama. |
| `atualizar dados()` | público | Atualiza os dados da hospedagem. Parâmetros e retorno: não especificado no diagrama. |

### `Foto`

**Descrição:** Imagem de uma `Hospedagem`. Não existe sem a hospedagem à qual pertence.

**Atributos:**

| Nome | Tipo | Visibilidade | Descrição |
|---|---|---|---|
| `arquivo` | `string` | privado | Referência ao arquivo da imagem. Formato da referência: não especificado no diagrama. |
| `descrição` | `string` | privado | Legenda ou descrição da foto. |

**Operações:** nenhuma no diagrama.

### `Disponibilidade`

**Descrição:** Período de uma `Hospedagem`, livre ou ocupado. O período pode estar bloqueado manualmente pelo proprietário ou ocupado por uma reserva.

**Atributos:**

| Nome | Tipo | Visibilidade | Descrição |
|---|---|---|---|
| `dataInicio` | `date` | privado | Início do período. |
| `dataFim` | `date` | privado | Fim do período. |
| `tipo` | `string` (MANUAL ou RESERVA) | privado | Origem do período: bloqueio manual ou reserva. |
| `motivo` | `string` | privado | Justificativa do período. Quando é obrigatório: não especificado no diagrama. |

**Operações:**

| Assinatura | Visibilidade | Descrição |
|---|---|---|
| `bloquear periodo()` | público | Bloqueia um período. Parâmetros e retorno: não especificado no diagrama. |
| `liberar periodo()` | público | Libera um período bloqueado. Parâmetros e retorno: não especificado no diagrama. |
| `estaLivre(periodo): boolean` | público | Indica se o período informado está livre. O tipo de `periodo` não está especificado no diagrama. |

## Associações

O diagrama traz sete relacionamentos: duas heranças, duas composições e três associações simples. Navegabilidade (setas) não está especificada nas associações e composições.

| Origem | Destino | Multiplicidade | Tipo (associação / composição / herança) | Descrição |
|---|---|---|---|---|
| `Cliente` | `Usuario` | não aplicável | herança | `Cliente` é um `Usuario`. |
| `Proprietário` | `Usuario` | não aplicável | herança | `Proprietário` é um `Usuario`. |
| `Usuario` | `Endereço` | 1 — 1 | associação | Cada usuário tem um endereço. |
| `Proprietário` | `Hospedagem` | 1 — 0..* | associação | Um proprietário possui zero ou mais hospedagens. |
| `Hospedagem` | `Endereço` | 1 — 1 | associação | Cada hospedagem tem um endereço. |
| `Hospedagem` | `Foto` | 1 — 0..* | composição | Uma hospedagem contém zero ou mais fotos; losango do lado de `Hospedagem`. |
| `Hospedagem` | `Disponibilidade` | 1 — 0..* | composição | Uma hospedagem contém zero ou mais períodos; losango do lado de `Hospedagem`. |

## Enumerações implícitas

Dois campos são `string` no diagrama, mas aceitam apenas um conjunto fixo de valores, e deveriam virar enumerações UML. Isso evita valores inválidos e deixa as restrições explícitas no modelo.

- `Usuario.tipo` ∈ {`CLIENTE`, `PROPRIETARIO`}.
- `Disponibilidade.tipo` ∈ {`MANUAL`, `RESERVA`}.

Outros campos podem merecer o mesmo tratamento (por exemplo, o status que `status disponibilidade ()` e `atualizar status reserva()` sugerem), mas o diagrama não lista seus valores: não especificado no diagrama.

## Regras de negócio não expressas no diagrama

O diagrama não traz restrições textuais nem OCL; as regras abaixo são candidatas inferidas dos nomes e dos tipos, a confirmar com a equipe antes da documentação OCL do próximo milestone.

- Os períodos de `Disponibilidade` de uma mesma `Hospedagem` não podem se sobrepor.
- `dataFim` não pode ser anterior a `dataInicio` em `Disponibilidade`.
- Uma `Disponibilidade` com `tipo` `MANUAL` exige `motivo` preenchido.
- `Usuario.tipo` deve ser coerente com a subclasse: `CLIENTE` para `Cliente` e `PROPRIETARIO` para `Proprietário`.
- `estaLivre(periodo)` deve retornar `false` quando o período intersectar qualquer `Disponibilidade` da hospedagem, seja `MANUAL` ou `RESERVA`.
- `cpf` e `email` provavelmente devem ser válidos e únicos por `Usuario`, por causa de `cadastrar ()` e `autenticar()`; o diagrama não diz.

## Pontos em aberto para o M3

O modelo ainda tem lacunas que afetam o escopo funcional. Os itens abaixo devem ser decididos antes do fechamento.

- **Avaliações sem classe:** `Cliente` tem `avaliar hospedagem()`, mas não há classe que guarde nota, comentário ou data, nem associação com `Hospedagem`.
- **Cupons sem classe:** `Proprietário` tem `gerenciar cupons()`, mas não existe classe `Cupom` nem relação com `Hospedagem` ou reserva.
- **Discriminador de herança:** `Usuario.tipo` convive com as subclasses `Cliente` e `Proprietário`. É preciso escolher: manter só a herança, manter só o campo `tipo`, ou manter ambos com regra de consistência (ver regras acima).
- **Reserva sem classe própria:** `reservar hospedagem()`, `cancelar reserva()` e `atualizar status reserva()` existem, mas a reserva só aparece como `Disponibilidade` de `tipo` `RESERVA`. Não há ligação entre `Cliente` e `Hospedagem` ou `Disponibilidade`, então não se sabe quem reservou.
- **`Endereço` duplicado no diagrama:** ele aparece duas vezes. Convém desenhar uma só classe com duas associações.
- **Assinaturas incompletas:** a maioria das operações não tem parâmetros nem tipo de retorno, e `Hospedagem.características` é um único `string` sem estrutura definida.
