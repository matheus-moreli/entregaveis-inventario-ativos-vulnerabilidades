# Trabalho 2 — Comandos para a apresentação

Roteiro para demonstrar a instância já implantada no servidor da UFU, sem interromper o serviço HTTP, reiniciar o contêiner ou apagar dados. Execute um comando de cada vez.

## 1. Conectar ao servidor (PowerShell ou terminal local)

```sh
ssh USUARIO@SERVIDOR_UFU
```

Substitua pelos dados de acesso fornecidos pela disciplina. É necessário estar em uma rede com acesso ao servidor. Não publique senhas.

## 2. Mostrar o contêiner, a porta e o tempo de atividade (após conectar via SSH)

```sh
sudo docker ps --filter name=trab02_2026_2_12621cbs217
```

Observe STATUS (Up ...), PORTS (2217) e NAMES. A coluna STATUS mostra o tempo de atividade aproximado.

## 3. Confirmar início, saúde e reinicializações

```sh
date
sudo docker inspect -f 'inicio={{.State.StartedAt}} ativo={{.State.Running}} reinicios={{.RestartCount}} saude={{.State.Health.Status}}' trab02_2026_2_12621cbs217
```

Compare o horário de início (UTC) com a hora atual. O estado esperado é ativo=true, saude=healthy; reinicios=0 comprova que não houve reinícios registrados pelo contador deste contêiner. Compare também com as evidências históricas; não presuma o estado atual antes de executar.

## 4. Confirmar que a aplicação responde e ver seu tempo de atividade

```sh
curl -fsS http://127.0.0.1:2217/saude
```

A rota mostra a saúde, o tempo de atividade da aplicação e a quantidade de ativos.

## 5. Mostrar a persistência dos dados

```sh
sudo docker inspect -f '{{range .Mounts}}{{.Type}} {{.Name}} -> {{.Destination}}{{println}}{{end}}' trab02_2026_2_12621cbs217
sudo docker exec trab02_2026_2_12621cbs217 ls -l /app/dados/inventario.json
```

O volume mantém o JSON em /app/dados independentemente do ciclo de vida do contêiner, desde que seja preservado e reutilizado.

## 6. Abrir o trabalho DENTRO do Docker

```sh
sudo docker exec -it trab02_2026_2_12621cbs217 python app.py
```

O menu interativo abre dentro do contêiner existente. O serviço HTTP continua em execução. Demonstre a consulta de ativos, vulnerabilidades, dependências, análise matemática e simulação. Use uma sessão de escrita por vez. Prefira simulações sem salvar para não modificar a base durante a apresentação.

Saia pelo menu do programa. Isso encerra apenas a sessão do menu, não o serviço HTTP.

## 7. Se pedirem os logs ou a imagem

```sh
sudo docker logs --tail 20 trab02_2026_2_12621cbs217
sudo docker inspect -f '{{.Config.Image}} {{.Image}}' trab02_2026_2_12621cbs217
```

Para confirmar que o serviço segue ativo após sair do menu, repita os comandos dos passos 2 e 4. Para encerrar a conexão SSH, digite:

```sh
exit
```

## Alternativa local (Windows)

Na pasta do repositório **do código**, não na pasta dos entregáveis:

```powershell
.\iniciar.bat
```

Para executar os testes localmente:

```powershell
.\iniciar.bat --testes
```

## Atenção

Durante a apresentação, não use docker stop, restart, rm, compose down, build ou prune na instância da entrega. Não é necessário recriá-la para abrir o menu. Se o contêiner não aparecer, consulte docker ps -a com o mesmo filtro e investigue antes de alterar qualquer coisa.

Referência da versão implantada: [documentação do código no commit bb40a384](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/blob/bb40a384/docs/implantacao-2217.md).
