# Diagrama de classes iPhone

Este projeto faz parte de um desafio da Digital Innovation One (DIO) que tem como objetivo modelar as funcionalidades de um iPhone através de diagramas de classes UML. A proposta é representar como o dispositivo pode atuar como reprodutor musical, aparelho telefônico e navegador internet, exemplificando os conceitos de orientação a objetos e abstração.

[![](https://mermaid.ink/img/pako:eNptUk1Pg0AQ_StkThgbUlopZQ8mjV48aIwaD4bLCFO6EXbIsGu0tf9dCmi0dA_7MfvmvTezu4OMcwIFWYlNc62xEKxS47VD32_YkBcEX5feA9XCubMst67RGZZjyKpGoXLDT1TSmo3OeIy5w3cqMGe5MZbEkO0h_dw5GCt5u_76MM49yxmKf_Y3VKNrjmNNayLTbHBg8atuUd6jFW2KAbtPzV_pcQX_tUtdtDrGVSR8xNQD0JLJ6ciKbok0yhWLkOZn3vqn1Ue9-S9OH_pVyz0W2qDvpDxtINd91Xf8jqtX9I_sOSz1Fn9YTvsY3msQ38MECtE5KCuOJtDWXuHhCB0gBbuhilJQ7TZHeUshNYecGs0Lc_WTJuyKDag1lk17cnXetmr4bL9R6Zp3xc5YULN53JGA2sEHqCgOFheLcBouoySZhVEygU9Q80UQzi6S5TyJ4ySazsP9BLad6jRYxtH-G4SI45g?type=png)](https://mermaid.live/edit#pako:eNptUk1Pg0AQ_StkThgbUlopZQ8mjV48aIwaD4bLCFO6EXbIsGu0tf9dCmi0dA_7MfvmvTezu4OMcwIFWYlNc62xEKxS47VD32_YkBcEX5feA9XCubMst67RGZZjyKpGoXLDT1TSmo3OeIy5w3cqMGe5MZbEkO0h_dw5GCt5u_76MM49yxmKf_Y3VKNrjmNNayLTbHBg8atuUd6jFW2KAbtPzV_pcQX_tUtdtDrGVSR8xNQD0JLJ6ciKbok0yhWLkOZn3vqn1Ue9-S9OH_pVyz0W2qDvpDxtINd91Xf8jqtX9I_sOSz1Fn9YTvsY3msQ38MECtE5KCuOJtDWXuHhCB0gBbuhilJQ7TZHeUshNYecGs0Lc_WTJuyKDag1lk17cnXetmr4bL9R6Zp3xc5YULN53JGA2sEHqCgOFheLcBouoySZhVEygU9Q80UQzi6S5TyJ4ySazsP9BLad6jRYxtH-G4SI45g)

>📌 Observação importante: Na implementação real, a abordagem mais correta seria ter serviços especializados que implementam cada interface, e a classe iPhone utilizaria esses serviços através de composição, em vez de implementar diretamente as interfaces.

## Classe iPhone
Classe principal que implementa todas as três interfaces, demonstrando a capacidade do dispositivo de funcionar como:
- Um reprodutor musical completo
- Um aparelho telefônico funcional
- Um navegador internet eficiente

## ReprodutorMusical
Interface que define o contrato para funcionalidades de reprodução de áudio:
- tocar(): Inicia a reprodução musical
- pausar(): Pausa a reprodução atual
- selecionarMusica(String musica): Seleciona uma música específica

## AparelhoTelefonico
Interface que estabelece os métodos para comunicação vocal:
- ligar(String numero): Realiza chamadas para um número específico
- atender(): Atende chamadas recebidas
- iniciarCorreioVoz(): Acessa as mensagens do correio de voz

## NavegadorInternet
Interface que define o comportamento para navegação web:
- exibirPagina(String url): Carrega uma página web específica
- adicionarNovaAba(): Abre nova aba de navegação
- atualizarPagina(): Recarrega a página atual

