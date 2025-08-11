#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

// Definições para habilidades e personagens
#define MAX_PERSONAGENS 10

typedef struct Habilidade {  // Eshiley
    char nome[50];
    struct Habilidade* esquerda;
    struct Habilidade* direita;
} Habilidade;

typedef struct {
    char nome[50];
    int tipo;  // 1 = Poção de Cura, 2 = Capa da Regeneração, 3 = Sacola de Imprevisões
    int usado; // 0 = NU, 1 = U
} Item;

typedef struct {
    char nome[50];
    char classe[50];
    int vida;
    int numero;  // Atribuindo número ao personagem
    Habilidade* habilidades; // Árvore binária de habilidades
    Item item;
} Personagem;


typedef struct {
    char nome[50];
    int vida;
    int ataque_minimo;
    int ataque_forte;
} Inimigo;

// Definindo variáveis globais
Personagem personagens[MAX_PERSONAGENS];
int totalPersonagens = 0;

// Função para exibir o menu
void exibirMenu() {
    printf("\n--- MENU RPG ---\n");
    printf("1. Criar Personagem\n");
    printf("2. Listar Personagens\n");
    printf("3. Iniciar Jogo\n");
    printf("4. Sair\n");
    printf("Escolha uma opção: ");
}

// Protótipos das funções
void escolherItem(Personagem* personagem);
void usarItem(Personagem* personagemEscolhido);
 // Acaba Eshiley
// Função para criar habilidades  
Habilidade* criarHabilidade(char* nome) {  // Lavinia
    Habilidade* novaHabilidade = (Habilidade*)malloc(sizeof(Habilidade));
    strcpy(novaHabilidade->nome, nome);
    novaHabilidade->esquerda = NULL;
    novaHabilidade->direita = NULL;
    return novaHabilidade;
}

// Função para adicionar uma habilidade à árvore
Habilidade* adicionarHabilidade(Habilidade* raiz, char* nome) {
    if (raiz == NULL) {
        return criarHabilidade(nome);
    }
    if (strcmp(nome, raiz->nome) < 0) {
        raiz->esquerda = adicionarHabilidade(raiz->esquerda, nome);
    } else {
        raiz->direita = adicionarHabilidade(raiz->direita, nome);
    }
    return raiz;
}

// Função para exibir habilidades da árvore
void exibirHabilidades(Habilidade* raiz) {
    if (raiz != NULL) {
        exibirHabilidades(raiz->esquerda);
        printf("- %s\n", raiz->nome);
        exibirHabilidades(raiz->direita);
    }
}

// Função para criar personagens
void criarPersonagem() {
    if (totalPersonagens >= MAX_PERSONAGENS) {
        printf("Limite de personagens alcançado!\n");
        return;
    }

    Personagem novoPersonagem;

    // Solicita nome e classe do personagem
    printf("Digite o nome do personagem: ");
    scanf("%s", novoPersonagem.nome);
    printf("Digite a classe do personagem (Mago, Guerreiro, Arqueiro): ");
    scanf("%s", novoPersonagem.classe); // Acaba lavinia

    // Define as habilidades baseadas na classe // Gabriel
    novoPersonagem.habilidades = NULL; // Inicializa a árvore de habilidades

    if (strcmp(novoPersonagem.classe, "Mago") == 0) {
        novoPersonagem.habilidades = adicionarHabilidade(novoPersonagem.habilidades, "Bola de Fogo");
        novoPersonagem.habilidades = adicionarHabilidade(novoPersonagem.habilidades, "Lança de Gelo");
    } else if (strcmp(novoPersonagem.classe, "Guerreiro") == 0) {
        novoPersonagem.habilidades = adicionarHabilidade(novoPersonagem.habilidades, "Estocada");
        novoPersonagem.habilidades = adicionarHabilidade(novoPersonagem.habilidades, "Fatiar");
        novoPersonagem.habilidades = adicionarHabilidade(novoPersonagem.habilidades, "Empalar");
    } else if (strcmp(novoPersonagem.classe, "Arqueiro") == 0) {
        novoPersonagem.habilidades = adicionarHabilidade(novoPersonagem.habilidades, "Flecha Rápida");
        novoPersonagem.habilidades = adicionarHabilidade(novoPersonagem.habilidades, "Tiro Perfurante");
    }

    // Define a vida e o número do personagem
    novoPersonagem.vida = 100;  // Exemplo de vida inicial
    novoPersonagem.numero = totalPersonagens + 1;

    // Chama a função para escolher um item
    escolherItem(&novoPersonagem);

    // Adiciona o personagem à lista
    personagens[totalPersonagens] = novoPersonagem;
    totalPersonagens++;

    printf("Personagem %s criado com sucesso!\n", novoPersonagem.nome);
}

// Função para listar os personagens
void listarPersonagens() {
    if (totalPersonagens == 0) {
        printf("Nenhum personagem criado ainda.\n");
        return;
    }

    printf("\n--- Lista de Personagens ---\n");
    for (int i = 0; i < totalPersonagens; i++) {
        printf("Número: %d | Nome: %s | Classe: %s | Vida: %d\n", personagens[i].numero, personagens[i].nome, personagens[i].classe, personagens[i].vida);
        printf("Habilidades:\n");
        exibirHabilidades(personagens[i].habilidades);
    }
}
// Acaba Gabriel 
// Função para criar inimigos
Inimigo criarInimigo(char nome[], int vida, int ataque_minimo, int ataque_forte) { // Caio
    Inimigo inimigo;
    strcpy(inimigo.nome, nome);
    inimigo.vida = vida;
    inimigo.ataque_minimo = ataque_minimo;
    inimigo.ataque_forte = ataque_forte;
    return inimigo;
}

// Função para realizar o ataque do personagem
void realizarAtaque(Personagem* personagemEscolhido, Inimigo* inimigoEscolhido, int ataqueEscolhido) {
    if (strcmp(personagemEscolhido->classe, "Mago") == 0) {
        if (ataqueEscolhido == 1) {
            printf("%s usou Bola de Fogo!\n", personagemEscolhido->nome);
            inimigoEscolhido->vida -= 20;  // Ataque de exemplo
        } else if (ataqueEscolhido == 2) {
            printf("%s usou Lança de Gelo!\n", personagemEscolhido->nome);
            inimigoEscolhido->vida -= 15;  // Ataque de exemplo
        }
    } else if (strcmp(personagemEscolhido->classe, "Guerreiro") == 0) {
        if (ataqueEscolhido == 1) {
            printf("%s usou Estocada!\n", personagemEscolhido->nome);
            inimigoEscolhido->vida -= 25;  // Ataque de exemplo
        } else if (ataqueEscolhido == 2) {
            printf("%s usou Fatiar!\n", personagemEscolhido->nome);
            inimigoEscolhido->vida -= 30;  // Ataque de exemplo
        } else if (ataqueEscolhido == 3) {
            printf("%s usou Empalar!\n", personagemEscolhido->nome);
            inimigoEscolhido->vida -= 35;  // Ataque de exemplo
        }
    } else if (strcmp(personagemEscolhido->classe, "Arqueiro") == 0) {
        if (ataqueEscolhido == 1) {
            printf("%s usou Flecha Rápida!\n", personagemEscolhido->nome);
            inimigoEscolhido->vida -= 18;  // Ataque de exemplo
        } else if (ataqueEscolhido == 2) {
            printf("%s usou Tiro Perfurante!\n", personagemEscolhido->nome);
            inimigoEscolhido->vida -= 22;  // Ataque de exemplo
        }
    }
}

void iniciarBatalha(Personagem* personagemEscolhido) {
    Inimigo golem = criarInimigo("Golem", 100, 12, 17);
    Inimigo dragaoNegro = criarInimigo("Dragão Negro", 70, 20, 25);
    Inimigo goblin = criarInimigo("Goblin", 30, 10, 14);

    Inimigo inimigos[] = {goblin, golem, dragaoNegro}; // Ordem: Goblin, Golem, Dragão
// Acaba Caio
    for (int i = 0; i < 3; i++) {  
        Inimigo inimigoEscolhido = inimigos[i];
        printf("\nVocê enfrentará o %s!\n", inimigoEscolhido.nome);

        // Iniciando o combate com o inimigo
        while (personagemEscolhido->vida > 0 && inimigoEscolhido.vida > 0) {
            int escolha_ataque;
            printf("\nEscolha seu ataque:\n");
            exibirHabilidades(personagemEscolhido->habilidades);
            printf("Escolha a habilidade (1 para primeiro ataque, 2 para segundo ataque, etc.): ");
            scanf("%d", &escolha_ataque);

            // Ataque do personagem
            if (strcmp(personagemEscolhido->classe, "Mago") == 0) {
                if (escolha_ataque == 1) {
                    printf("%s usou Bola de Fogo!\n", personagemEscolhido->nome);
                    inimigoEscolhido.vida -= 20;  // Exemplo de dano
                } else if (escolha_ataque == 2) {
                    printf("%s usou Lança de Gelo!\n", personagemEscolhido->nome);
                    inimigoEscolhido.vida -= 15;  // Exemplo de dano
                }
            } else if (strcmp(personagemEscolhido->classe, "Guerreiro") == 0) {
                if (escolha_ataque == 1) {
                    printf("%s usou Estocada!\n", personagemEscolhido->nome);
                    inimigoEscolhido.vida -= 25;  // Exemplo de dano
                } else if (escolha_ataque == 2) {
                    printf("%s usou Fatiar!\n", personagemEscolhido->nome);
                    inimigoEscolhido.vida -= 30;  // Exemplo de dano
                } else if (escolha_ataque == 3) {
                    printf("%s usou Empalar!\n", personagemEscolhido->nome);
                    inimigoEscolhido.vida -= 35;  // Exemplo de dano
                }
            } else if (strcmp(personagemEscolhido->classe, "Arqueiro") == 0) {
                if (escolha_ataque == 1) {
                    printf("%s usou Flecha Rápida!\n", personagemEscolhido->nome);
                    inimigoEscolhido.vida -= 18;  // Exemplo de dano
                } else if (escolha_ataque == 2) {
                    printf("%s usou Tiro Perfurante!\n", personagemEscolhido->nome);
                    inimigoEscolhido.vida -= 22;  // Exemplo de dano
                }
            }

            // Verifica se o inimigo foi derrotado
            if (inimigoEscolhido.vida <= 0) {
                printf("\nVocê derrotou o %s!\n", inimigoEscolhido.nome);
                break;
            }

            // Ataque do inimigo
            printf("\nO %s está atacando!\n", inimigoEscolhido.nome);
            int dano_inimigo = (rand() % (inimigoEscolhido.ataque_forte - inimigoEscolhido.ataque_minimo + 1)) + inimigoEscolhido.ataque_minimo;
            printf("%s causou %d de dano!\n", inimigoEscolhido.nome, dano_inimigo);
            personagemEscolhido->vida -= dano_inimigo;

            // Verifica se o personagem foi derrotado
            if (personagemEscolhido->vida <= 0) {
                printf("\nVocê foi derrotado por %s!\n", inimigoEscolhido.nome);
                break;
            } // Acaba Asaff 

            // Opção de usar item // Leo
            char usar_item;
            printf("Deseja usar um item? (S/N): ");
            scanf(" %c", &usar_item);
            if (usar_item == 'S' || usar_item == 's') {
                usarItem(personagemEscolhido);
            }

            // Mostra as vidas restantes
            printf("\nSeu personagem tem %d de vida restante.\n", personagemEscolhido->vida);
            printf("O %s tem %d de vida restante.\n", inimigoEscolhido.nome, inimigoEscolhido.vida);
        }

        // Verifica se o personagem foi derrotado no final do combate
        if (personagemEscolhido->vida <= 0) {
            printf("\nVocê perdeu a batalha!\n");
            break;
        }
    }
}

//Escolha de item durate a criação de personagem
void escolherItem(Personagem* personagem) {
    printf("\033[33mEscolha um item para seu personagem:\033[m\n");
    printf("[1] Poção de Cura (Aumenta de 10 a 60 de HP)\n");
    printf("[2] Capa da Regeneração (Ganha de 10 a 20 de HP por rodada)\n");
    printf("[3] Sacola de Imprevisões (Aleatório: Dano, Morte, Cura, ou Nenhum)\n");
    
    int escolha;
    scanf("%d", &escolha);

    Item novoItem;
    novoItem.usado = 0;

    switch (escolha) {
        case 1:
            strcpy(novoItem.nome, "Poção de Cura");
            novoItem.tipo = 1;
            break;
        case 2:
            strcpy(novoItem.nome, "Capa da Regeneração");
            novoItem.tipo = 2;
            break;
        case 3:
            strcpy(novoItem.nome, "Sacola de Imprevisões");
            novoItem.tipo = 3;
            break;
        default:
            printf("Opção inválida. Nenhum item escolhido.\n");
            return;
    }

    personagem->item = novoItem;
    printf("Item '%s' foi atribuído a %s!\n", novoItem.nome, personagem->nome);
}


// Função de usar item durante a batalha
void usarItem(Personagem* personagemEscolhido) {
    if (personagemEscolhido->item.usado) {
        printf("Você já usou o item!\n");
        return;  // Apenas retorna ao loop da batalha, sem sair do programa
    }

    printf("Escolha usar o item: %s\n", personagemEscolhido->item.nome);
    if (personagemEscolhido->item.tipo == 1) {
        int cura = (rand() % 51) + 10;  // Poção de cura de 10 a 60
        personagemEscolhido->vida += cura;
        printf("Poção de cura usada! Você ganhou %d de vida.\n", cura);
        personagemEscolhido->item.usado = 1;  // Marca o item como usado

    } else if (personagemEscolhido->item.tipo == 2) {
        int regeneracao = (rand() % 11) + 10;  // Capa de regeneração de 10 a 20
        personagemEscolhido->vida += regeneracao;
        printf("Capa da regeneração ativada! Você ganhou %d de vida.\n", regeneracao);

    } else if (personagemEscolhido->item.tipo == 3) {
        int acao = rand() % 5;  // Sacola de imprevisões
        if (acao == 0) {
            personagemEscolhido->vida -= 30;
            printf("Sacola de Imprevisões: Você levou 30 de dano!\n");
        } else if (acao == 1) {
            printf("Sacola de Imprevisões: Você morreu instantaneamente!\n");
            personagemEscolhido->vida = 0;
        } else if (acao == 2) {
            personagemEscolhido->vida += 150;
            printf("Sacola de Imprevisões: Você curou 150 de vida!\n");
        } else if (acao == 3) {
            personagemEscolhido->vida += 50;
            printf("Sacola de Imprevisões: Você curou 50 de vida!\n");
        } else {
            printf("Sacola de Imprevisões: Nada aconteceu.\n");
        }
        personagemEscolhido->item.usado = 1;  // Marca o item como usado
    }
} // Acaba Leo


// Função principal  // Arthur 
int main() {
    srand(time(NULL));

    int opcao_menu;
    Personagem* personagemEscolhido = NULL;

    while (1) {
        exibirMenu();
        scanf("%d", &opcao_menu);

        if (opcao_menu == 1) {
            criarPersonagem();  // Chama a função para criar personagem
        } else if (opcao_menu == 2) {
            listarPersonagens();  // Chama a função para listar os personagens
        } else if (opcao_menu == 3) {
            printf("Escolha o número do personagem para a batalha:\n");
            listarPersonagens();  // Exibe a lista de personagens
            int escolha_personagem;
            scanf("%d", &escolha_personagem);

            if (escolha_personagem < 1 || escolha_personagem > totalPersonagens) {
                printf("Escolha inválida. Tente novamente.\n");
                continue;
            }

            personagemEscolhido = &personagens[escolha_personagem - 1];
            printf("Você escolheu: %s (Classe: %s)\n", personagemEscolhido->nome, personagemEscolhido->classe);

            // Inicia a batalha
            Inimigo inimigos[] = {
                criarInimigo("Goblin", 30, 10, 14),
                criarInimigo("Golem", 100, 12, 17),
                criarInimigo("Dragão Negro", 70, 20, 25)
            };

            for (int i = 0; i < 3; i++) {
                Inimigo inimigoEscolhido = inimigos[i];
                printf("\n\033[31mVocê enfrentará o %s!\033[m\n", inimigoEscolhido.nome);

                // Iniciando o combate com o inimigo
                while (personagemEscolhido->vida > 0 && inimigoEscolhido.vida > 0) {
                    int escolha_ataque;
                    printf("\nEscolha sua ação:\n");

                    // Exibe as habilidades de acordo com a classe do personagem
                    exibirHabilidades(personagemEscolhido->habilidades);
                    printf("- Usar item (%s)\n", personagemEscolhido->item.usado ? "\033[31mJá usado\033[m" : personagemEscolhido->item.nome);
                    printf("Escolha a habilidade (1 para primeiro ataque, 2 para segundo ataque, etc.): ");
                    scanf("%d", &escolha_ataque); 
// Acaba Arthur
                    // Ataque do personagem baseado na classe   // Miguel 
                    if (strcmp(personagemEscolhido->classe, "Mago") == 0) {
                        if (escolha_ataque == 1) {
                            printf("%s usou Bola de Fogo!\n", personagemEscolhido->nome);
                            inimigoEscolhido.vida -= 20;  // Ataque de exemplo para o Mago
                        } else if (escolha_ataque == 2) {
                            printf("%s usou Lança de Gelo!\n", personagemEscolhido->nome);
                            inimigoEscolhido.vida -= 15;  // Ataque de exemplo para o Mago
                        }
                    } else if (strcmp(personagemEscolhido->classe, "Guerreiro") == 0) {
                        if (escolha_ataque == 1) {
                            printf("%s usou Estocada!\n", personagemEscolhido->nome);
                            inimigoEscolhido.vida -= 25;  // Ataque de exemplo para o Guerreiro
                        } else if (escolha_ataque == 2) {
                            printf("%s usou Fatiar!\n", personagemEscolhido->nome);
                            inimigoEscolhido.vida -= 30;  // Ataque de exemplo para o Guerreiro
                        } else if (escolha_ataque == 3) {
                            printf("%s usou Empalar!\n", personagemEscolhido->nome);
                            inimigoEscolhido.vida -= 35;  // Ataque de exemplo para o Guerreiro
                        }
                    } else if (strcmp(personagemEscolhido->classe, "Arqueiro") == 0) {
                        if (escolha_ataque == 1) {
                            printf("%s usou Flecha Rápida!\n", personagemEscolhido->nome);
                            inimigoEscolhido.vida -= 18;  // Ataque de exemplo para o Arqueiro
                        } else if (escolha_ataque == 2) {
                            printf("%s usou Tiro Perfurante!\n", personagemEscolhido->nome);
                            inimigoEscolhido.vida -= 22;  // Ataque de exemplo para o Arqueiro
                        }
                    }

                    printf("O %s agora tem %d de vida.\n", inimigoEscolhido.nome, inimigoEscolhido.vida);

                    if (inimigoEscolhido.vida <= 0) {
                        printf("Você derrotou o %s!\n", inimigoEscolhido.nome);
                        break;
                    }

                    if (escolha_ataque == 3) { // Usar item
                            usarItem(personagemEscolhido);
                            break;  
                    }

                    // Ataque do inimigo
                    printf("%s Ataca!\n", inimigoEscolhido.nome);
                    personagemEscolhido->vida -= inimigoEscolhido.ataque_minimo;  // Ataque do inimigo
                    printf("Você agora tem %d de vida.\n", personagemEscolhido->vida);

                    if (personagemEscolhido->vida <= 0) {
                        printf("Você foi derrotado pelo %s...\n", inimigoEscolhido.nome);
                        break;
                    }
                }
                
                if (personagemEscolhido->vida <= 0) {
                    printf("Fim de jogo! Você foi derrotado.\n");
                    break;
                }
            }

        } else if (opcao_menu == 4) {
            printf("Saindo do jogo... Até logo!\n");
            break;  // Encerra o loop e sai do jogo
        } else {
            printf("Opção inválida! Tente novamente.\n");
        }
    }

    return 0;
}
