# Guia Completo de Permissões de Arquivos no Linux: Comandos `chmod` e `chown`


## 1. Introdução às Permissões de Arquivos no Linux

O sistema operacional Linux, como um sistema multiusuário, utiliza um modelo robusto de permissões para controlar quem pode acessar e o que pode fazer com arquivos e diretórios. Entender e gerenciar essas permissões é fundamental para a segurança e a estabilidade do sistema [1].

As permissões são exibidas ao listar arquivos com o comando `ls -l`. A primeira coluna da saída mostra o tipo de arquivo e as permissões de acesso, que consistem em 10 caracteres:

| Posição | Significado | Exemplo: `-rwxr-xr--` |
| :---: | :---: | :---: |
| 1 | Tipo de arquivo (d=diretório, -=arquivo, l=link simbólico) | `-` (Arquivo) |
| 2-4 | Permissões para o **Proprietário** (User) | `rwx` (Leitura, Escrita, Execução) |
| 5-7 | Permissões para o **Grupo** (Group) | `r-x` (Leitura, Execução) |
| 8-10 | Permissões para **Outros** (Others) | `r--` (Leitura) |

### 1.1. Tipos de Permissão

Existem três tipos básicos de permissão que podem ser aplicados a cada uma das três categorias de usuários (Proprietário, Grupo, Outros):

| Símbolo | Nome | Valor Octal | Ação em Arquivos | Ação em Diretórios |
| :---: | :---: | :---: | :---: | :---: |
| **r** | Leitura (Read) | 4 | Visualizar o conteúdo do arquivo. | Listar o conteúdo do diretório (`ls`). |
| **w** | Escrita (Write) | 2 | Modificar ou excluir o arquivo. | Criar, renomear ou excluir arquivos dentro do diretório. |
| **x** | Execução (Execute) | 1 | Executar o arquivo (se for um script ou programa). | Entrar no diretório (`cd`). |
| **-** | Nenhuma Permissão | 0 | Nenhuma das ações acima. | Nenhuma das ações acima. |

## 2. O Comando `chmod` (Change Mode)

O comando `chmod` é usado para alterar as permissões de acesso de arquivos e diretórios. Ele pode ser usado de duas maneiras principais: o modo simbólico e o modo octal [2].

### 2.1. Modo Octal (Numérico)

O modo octal é a forma mais comum e rápida de definir permissões. Ele usa a soma dos valores numéricos das permissões (r=4, w=2, x=1) para cada uma das três categorias (Proprietário, Grupo, Outros).

A sintaxe é: `chmod [Proprietário][Grupo][Outros] [arquivo/diretório]`

| Permissão | Valor Octal | Descrição |
| :---: | :---: | :---: |
| **7** | 4 + 2 + 1 | Leitura, Escrita e Execução (`rwx`) |
| **6** | 4 + 2 + 0 | Leitura e Escrita (`rw-`) |
| **5** | 4 + 0 + 1 | Leitura e Execução (`r-x`) |
| **4** | 4 + 0 + 0 | Somente Leitura (`r--`) |
| **0** | 0 + 0 + 0 | Nenhuma Permissão (`---`) |

**Exemplos Práticos (Modo Octal):**

| Comando | Descrição | Permissão Resultante |
| :---: | :---: | :---: |
| `chmod 755 script.sh` | Proprietário: rwx (7); Grupo: r-x (5); Outros: r-x (5). | `-rwxr-xr-x` |
| `chmod 644 arquivo.txt` | Proprietário: rw- (6); Grupo: r-- (4); Outros: r-- (4). | `-rw-r--r--` |
| `chmod 700 pasta` | Apenas o proprietário tem acesso total (rwx). | `drwx------` |
| `chmod -R 660 pasta` | Aplica `rw-rw----` recursivamente em todos os arquivos e subdiretórios. | `-rw-rw----` |

### 2.2. Modo Simbólico

O modo simbólico permite adicionar (`+`), remover (`-`) ou definir (`=`) permissões de forma incremental, sem afetar as outras permissões.

A sintaxe é: `chmod [quem][operação][permissão] [arquivo/diretório]`

| Quem | Descrição |
| :---: | :---: |
| **u** | Proprietário (User) |
| **g** | Grupo (Group) |
| **o** | Outros (Others) |
| **a** | Todos (All) |

| Operação | Descrição |
| :---: | :---: |
| **+** | Adicionar a permissão |
| **-** | Remover a permissão |
| **=** | Definir exatamente a permissão |

**Exemplos Práticos (Modo Simbólico):**

| Comando | Descrição |
| :---: | :---: |
| `chmod u+x script.sh` | Adiciona permissão de execução (`x`) para o proprietário (`u`). |
| `chmod g-w arquivo.txt` | Remove permissão de escrita (`w`) do grupo (`g`). |
| `chmod o=r arquivo.txt` | Define a permissão de "Outros" (`o`) para ser *apenas* leitura (`r`). |
| `chmod a+rw arquivo.txt` | Adiciona leitura e escrita para todos (`a`). |
| `chmod ug+w,o-r arquivo.txt` | Adiciona escrita para proprietário e grupo, e remove leitura de outros. |

## 3. O Comando `chown` (Change Owner)

O comando `chown` é usado para alterar o proprietário (usuário) e/ou o grupo de um arquivo ou diretório. Este comando geralmente requer privilégios de superusuário (`sudo`) [3].

A sintaxe básica é: `chown [novo_proprietário]:[novo_grupo] [arquivo/diretório]`

**Exemplos Práticos:**

| Comando | Descrição |
| :---: | :---: |
| `sudo chown joao arquivo.txt` | Altera o proprietário do arquivo para o usuário `joao`. O grupo permanece o mesmo. |
| `sudo chown :devs arquivo.txt` | Altera apenas o grupo do arquivo para `devs`. O proprietário permanece o mesmo. |
| `sudo chown joao:devs arquivo.txt` | Altera o proprietário para `joao` e o grupo para `devs`. |
| `sudo chown -R joao:devs /var/www/html` | Altera o proprietário e o grupo recursivamente (`-R`) para todos os arquivos e subdiretórios dentro de `/var/www/html`. |
| `sudo chown .devs arquivo.txt` | Forma alternativa de alterar apenas o grupo (usando um ponto `.` ou dois pontos `:` antes do nome do grupo). |

