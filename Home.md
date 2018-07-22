Welcome to the easywaze wiki!

## Descrição

nothing...

## Arquivos / diretórios
~/.easywaze/
~/.easywaze/database
~/.easywaze/captures/*.yml

## Comandos

### update
Atualiza o easywaze.

### version
Exibe a versão do easywaze.

### help
Exibe ajuda e link para a wiki do projeto no GitHub.


### capture <Collection>
Administra a(s) capture(s).

### capture create
Criar um novo projeto de captura. O código-fonte será baseado no repositório …
Será interativo com os seguintes passos:

- Qual é o nome da sua cidade?
- Copie o polígono do site do Waze CCP
- Definir frequência da captura.
   - 1 min | 2 min | 5 min | 10 min [Mostra uma estimativa do tamanho da captura por mês]

Artefato de saída:
- Arquivo .yml com as configurações da captura.

### capture ls
Lista todas as capturas existentes.

### capture update <capture_id>
Atualiza o nome e/ou os polígonos de uma captura e/ou a frequẽncia de captura.

### capture rm <capture_id>
Destrói uma captura existente.

### capture status
- Exibe informações das capturas em executação e as inativas.
- Exibe informações do host sobre o total de dados baixados e os espaço disponível em disco.

### capture start <capture_id>
Inicia a execução de uma captura.

### capture stop <capture_id>
Para a execução de uma captura.

### capture rm <capture_id>
Destrói uma captura existente.

### capture help
Ajuda.

### capture test <capture_id>
Executa a captura apenas uma vez e testa-a.

### capture export <capture_id> <capture_type> <raw_json, csv>
Exporta arquivos com conteúdo bruto que foi capturado.

### analyze <Collection>
Qualquer coisa pra analisar as captures.

### analyze prepare <capture_id>  <postgres> <capture_type> <date_interval>
- Prepara um banco de análise com os dados em um intervalo de tempo.
- Retualiza em background o banco de dados a cada 24 horas.
- Retorna uma porta, login e senha do postgres pro usuário.


### alert <Collection>
Dispara eventos baseado em determinadas regras.



