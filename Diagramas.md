# Diagramas

Bem-vindo a página de diagramas! Aqui você irá encontrar os diagramas relacionados aos casos de uso, diagramas de classe e diagramas de sequência.

## Diagramas de Caso de Uso do Sistema

A seguir serão mostradas os casos de uso do sistema, cada conjunto de caso de uso será feito uma explicação logo abaixo.

![Diagrama de caso de uso 1](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/usecases_diagrams/pe_na_pedra_usecase_1.png)

Um trilheiro é uma pessoa que realiza trilha. O administrador é um papel que um trilheiro exerce, ele coordena o grupo Pé na Pedra. Para um trilheiro ser administador, é necessário que outro administrador eleve seus privilégios.

![Diagrama de caso de uso 2](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/usecases_diagrams/pe_na_pedra_usecase_2.png)

O administrador é capaz de criar uma trilha. A trilha é feita mapeando a rota, muito semelhante ao aplicativo Strava. Também é informado dados da trilha como, nome, dificuldade, rota, etc. O administrador é capaz de banir membros que desrespeite as regras do grupo Pé na Pedra.

![Diagrama de caso de uso 3](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/usecases_diagrams/pe_na_pedra_usecase_3.png)

![Diagrama de caso de uso 4](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/usecases_diagrams/pe_na_pedra_usecase_4.png)

![Diagrama de caso de uso 5](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/usecases_diagrams/pe_na_pedra_usecase_5.png)

![Diagrama de caso de uso 6](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/usecases_diagrams/pe_na_pedra_usecase_6.png)

![Diagrama de caso de uso 7](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/usecases_diagrams/pe_na_pedra_usecase_7.png)

![Diagrama de caso de uso 8](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/usecases_diagrams/pe_na_pedra_usecase_8.png)

## Diagramas de Classe do Sistema

A seguir serão mostradas os diagramas de classe do sistema.

![Diagrama de classe 1](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/class_diagrams/pe_na_pedra_class_diagram_1.png)

`HikerModel` se refere a classe do trilheiro. `CoordinatesModel` se refere a classe de coordenadas, onde guardará dados como latitude, logitude e endereço. Elas usam um tipo definido criado, o `JsonMap`, que é um `Map<String, dynamic>`, um `hashmap` com chaves do tipo `String` e chaves do tipo `dynamic`.

Esses modelos possuem dois métodos, o `toJson`, que converte o objeto para um `json`, e o `fromJson`, onde recebe uma resposta do tipo `JsonMap` atribuindo cada chave do `hashmap` a um atributo de um novo objeto criado do modelo e retornando o mesmo. `fromJson` em todo modelo é um construtor nomeado, uma técnica do dart, capaz de criar vários construtores diferentes.

![Diagrama de classe 2](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/class_diagrams/pe_na_pedra_class_diagram_2.png)

`TrailModel` é o modelo da trilha, cada trilha possui um `id`, `name`, `difficulty`, `location` e uma lista de coordenadas que define a rota (`route`). `CoordinatesList` é um tipo definido criado, é uma lista de modelos de coordenadas, `List<CoordinatesModel>`.

`MonthlyEventModel` é o modelo do calendário mensal de eventos, ele possui uma lista de eventos do tipo definido criado `EventslList`, tendo `toJson` e o construtor `fromJson`.

`EventModel` é o modelo de um evento, o evento caracterizado por um conjunto de no máximo trinta trilheiros, dada por `HikersList`, um tipo definido criado, que é um `List<Hiker>`, uma trilha, um ponto de encontro, um horário de encontro e uma data para o evento.

![Diagrama de classe 3](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/class_diagrams/pe_na_pedra_class_diagram_3.png)

`MonthlyEventController` é o controlador responsável por adicionar e remover eventos de um mês especifico.

`EventController` é o responsável por gerenciar a classe de modelo, podendo adicionar trilheiros, respeitando o limite superior, remover trilheiro, mudar ponto de encontro, horário de encontro e data da trilha.

![Diagrama de classe 4](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/class_diagrams/pe_na_pedra_class_diagram_4.png)

`AuthFormController`, `TrailFormController`, `HikerEditFormController` são _mixins_ responsáveis por conterem os métodos de validação e salvamento dos dados do formulário. Eles utilizam do `JsonMap` para definir o tipo do `formData, um `HashMap` onde as chaves são do tipo `String` e os valores são dinâmicos(`dynamic`). O `formData` guarda os valores dos campos para uma validação posteriori.

![Diagrama de classe 5](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/class_diagrams/pe_na_pedra_class_diagram_5.png)

`AuthOrHomeView` é um _widget_ responsável por decidir se será feito o _sing up_(`SignUpView`) ou _sign in_(`SignInView`), caso não esteja autenticado no sistema, ou mostrar a tela de _home_ caso esteja autenticado no sistema.

`SignInView` e `SignUpView` utilizam o `AuthFormController` para controlar a autenticação do usuário.

![Diagrama de classe 6](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/class_diagrams/pe_na_pedra_class_diagram_6.png)

![Diagrama de classe 7](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/class_diagrams/pe_na_pedra_class_diagram_7.png)

![Diagrama de classe 8](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/class_diagrams/pe_na_pedra_class_diagram_8.png)

![Diagrama de classe 9](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/class_diagrams/pe_na_pedra_class_diagram_9.png)

## Diagrama de sequência

![Diagrama de sequência 1](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_1.png)

![Diagrama de sequência 2](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_2.png)

![Diagrama de sequência 3](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_3.png)

![Diagrama de sequência 4](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_4.png)

![Diagrama de sequência 5](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_5.png)

![Diagrama de sequência 6](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_6.png)

![Diagrama de sequência 7](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_7.png)

![Diagrama de sequência 8](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_8.png)

![Diagrama de sequência 9](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_9.png)

![Diagrama de sequência 10](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_10.png)

![Diagrama de sequência 11](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_11.png)

![Diagrama de sequência 12](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_12.png)

![Diagrama de sequência 13](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_13.png)

![Diagrama de sequência 14](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_15.png)

![Diagrama de sequência 15](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_15.png)

![Diagrama de sequência 16](https://github.com/tiagors09/pe_na_pedra/blob/main/docs/diagrams/out/sequence_diagrams/pe_na_pedra_sequence_diagram_16.png)
