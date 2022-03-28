## Configurações Gerais

| Configuração | Descrição de Funcionamento | Informações Extras |
| --- | --- |  --- |
| Buscar novas atualizações ao iniciar o AutoFBackup | Obtém e instala a versão mais recente do AutoFBackup | **Em desenvolvimento** |
| Iniciar com o Windows | Executa o AutoFBackup automaticamente após a inicialização do Windows | |



## Configurações de Backups

| Configuração | Descrição de Funcionamento | Mutável? | Informações Extras |
| --- | --- |  --- | --- |
| Salvar Backups em | Diretório onde o AutoFBackup irá salvar o Arquivo de Backup para o(s) Banco(s) de Dados durante a(s) rotina(s). | Sim |
| Opções do Backup | Flags que indicam as opções aplicadas durante a criação do Arquivo de Backup. | Sim | Veja mais em: ... |
| Executar Aplicativo Antes do Backup: | Aplicativo executado antes da criação do Arquivo de Backup. | Sim | **O AutoFBackup não irá aguardar a conclusão do Aplicativo, apenas irá executá-lo.** |
| Argumentos¹: | Argumentos para a Configuração "Executar Aplicativo Antes do Backup". | Sim |
| Executar Aplicativo Depois do Backup: | Aplicativo executado depois da criação do Arquivo de Backup. | Sim | **O AutoFBackup não irá aguardar a conclusão do Aplicativo, apenas irá executá-lo.** / **O Aplicativo só será executado caso haja êxito na criação do Arquivo de Backup.**|
| Argumentos²: | Argumentos para a Configuração "Executar Aplicativo Depois do Backup". | Sim |
| Excluir Arquivos de Backup mais antigos que | O AutoFBackup excluirá arquivos cuja extensão seja: zip ou fbk do Diretório de Backups informado, respeitando a regra de dias inserida. | Sim | **Este processo só será executado caso haja êxito na criação do Arquivo de Backup.** / **Cuidado ao salvar arquivos pessoais no Diretório de Backups se essa opção estiver ativa.** |

## Sobre Configurações Mutáveis 
**Configurações com "Mutável" igual a "Sim" podem ser sobrescritas para cada Arquivo de Rotina**. 
Veja mais sobre Como Criar Arquivos de Rotina em ...