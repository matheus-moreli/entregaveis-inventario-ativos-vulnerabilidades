# Trabalho 2 — Guia completo de comandos para apresentação

**Objetivo:** acessar o servidor da UFU, comprovar a execução contínua, mostrar a persistência, abrir a aplicação e apresentar os testes. Execute um comando por vez. Nenhum comando deste roteiro exige reiniciar ou reconstruir o contêiner da entrega.

## 1. Acesso ao servidor — PowerShell do computador

```powershell
ssh 12621CBS217@10.0.99.150
```

Conecta ao servidor pela rede da disciplina. O endereço é privado; pode exigir a rede institucional ou acesso autorizado. Não armazene senhas no repositório. Este endereço foi usado no roteiro da apresentação; confirme a conexão no seu terminal.

## 2. Docker — executar após conectar via SSH

### 2.1. Mostrar o contêiner e o tempo de atividade

```sh
sudo docker ps --filter name=trab02_2026_2_12621cbs217
```

STATUS indica o tempo ativo; PORTS mostra a porta; NAMES identifica o contêiner.

### 2.2. Mostrar início, reinícios e saúde

```sh
sudo docker inspect -f 'Inicio: {{.State.StartedAt}} | Ativo: {{.State.Running}} | Reinicios: {{.RestartCount}} | Saude: {{.State.Health.Status}}' trab02_2026_2_12621cbs217
```

Esperado: ativo=true, reinícios=0 e healthy. O horário de início é UTC. Compare com a hora atual:

```sh
date -u
```

O contador registra reinícios deste contêiner; compare também ID, imagem, horário de início e evidências anteriores para verificar a continuidade.

### 2.3. Mostrar imagem e identificador

```sh
sudo docker inspect -f 'ID={{.Id}} Imagem={{.Config.Image}} SHA={{.Image}}' trab02_2026_2_12621cbs217
```

Identifica exatamente o contêiner e a imagem usada.

### 2.4. Verificar a saúde da aplicação

```sh
curl -fsS http://127.0.0.1:2217/saude
```

Mostra se o serviço HTTP responde e os indicadores publicados pela aplicação, incluindo tempo de atividade e quantidade de ativos.

### 2.5. Mostrar o volume persistente

```sh
sudo docker inspect -f '{{range .Mounts}}{{.Type}} {{.Name}} -> {{.Destination}}{{println}}{{end}}' trab02_2026_2_12621cbs217
```

Mostra o volume e seu destino /app/dados. Os dados permanecem se o mesmo volume for preservado e reutilizado.

### 2.6. Mostrar o arquivo JSON

```sh
sudo docker exec trab02_2026_2_12621cbs217 ls -lh /app/dados/inventario.json
```

Comprova a existência do arquivo sem exibir dados do inventário.

### 2.7. Mostrar os logs

```sh
sudo docker logs --tail 20 trab02_2026_2_12621cbs217
```

Mostra os últimos registros do serviço. Evite exibir informações sensíveis na apresentação.

## 3. Abrir o trabalho dentro do Docker

```sh
sudo docker exec -it trab02_2026_2_12621cbs217 python app.py
```

Abre o menu interativo sem interromper o serviço HTTP. Demonstre equipamentos, vulnerabilidades, dependências, análise matemática e simulações. Prefira simulações sem salvar; use apenas uma sessão de escrita por vez. Saia pelo menu antes de executar novos comandos no shell.

## 4. Preparar os testes dentro do Docker (uma vez)

O Dockerfile de produção instala requirements.txt, não requirements-dev.txt. Se o menu Diagnóstico e testes informar que falta Pytest, isso significa que a suíte não foi executada.

```sh
sudo docker exec -it trab02_2026_2_12621cbs217 python -m pip install --target /tmp/inventario-testes -r /app/requirements-dev.txt
```

Instala Pytest, NumPy e Black em diretório temporário, sem reiniciar o contêiner. Exige acesso ao índice de pacotes; pode falhar se a rede não permitir. A instalação temporária não faz parte da imagem nem do volume persistente.

Verificar se Pytest e NumPy ficaram disponíveis:

```sh
sudo docker exec -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -c "import pytest,numpy; print('Pytest:',pytest.__version__,'NumPy:',numpy.__version__)"
```


### 4.1. Abrir o menu com os testes habilitados

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python app.py
```

Selecione Diagnóstico e testes. Saia do menu para executar os comandos a seguir.

## 5. Executar testes no Docker

Todos os comandos abaixo pressupõem a preparação do passo 4. Os testes automatizados usam a suíte do projeto; não faça alterações manuais na base de produção para demonstrá-los.

### 5.1. Todos os testes — detalhado (recomendado)

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest -v
```

Mostra cada caso de teste com PASSED/FAILED/SKIPPED e resumo final. A última validação documentada registrou 101 aprovados; confirme o resultado atual.

### 5.2. Todos os testes — resumido

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python app.py --testes
```

Usa a entrada de testes da própria aplicação.

### 5.3. Listar casos sem executá-los

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest --collect-only -q
```

Mostra quais testes foram descobertos.

### 5.4. Testes individuais

**test_inventario.py — Inventário, operações e regras.**

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_inventario.py -v
```

**test_risco.py — Álgebra linear, matrizes e cálculo de risco.**

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_risco.py -v
```

**test_conferencia_numpy.py — Validação independente do modelo matemático com NumPy.**

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_conferencia_numpy.py -v
```

**test_extensibilidade.py — Expansão do sistema e tipos personalizados.**

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_extensibilidade.py -v
```

**test_interface_rica.py — Interface interativa do terminal.**

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_interface_rica.py -v
```

**test_servico.py — Serviço HTTP e API.**

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_servico.py -v
```

**test_auditoria.py — Auditoria de acessos, limites e registros.**

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_auditoria.py -v
```

**test_barreiras.py — Autenticação, proteção de rotas e respostas HTTP.**

```sh
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_barreiras.py -v
```

## 6. Verificar a API sem alterar os dados

### 6.1. Contrato OpenAPI

```sh
curl -fsS http://127.0.0.1:2217/openapi.json
```

Mostra o contrato público da API.

### 6.2. Conferir que a rota protegida exige autenticação

```sh
curl -s -o /dev/null -w '%{http_code}\\n' http://127.0.0.1:2217/v1/ativos
```

Esperado: 401 sem credencial. A consulta pode gerar registro de auditoria; não faça tentativas repetidas. Não mostre a senha da API.

## 7. Alternativa local — Windows, na raiz do repositório do código

Se ainda não tiver o código no computador, clone-o:

```powershell
git clone https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades.git
```


```powershell
cd inventario-ativos-vulnerabilidades
```

Se já tiver a pasta, apenas entre nela. Não clone dentro do repositório dos entregáveis.

### 7.1. Abrir a aplicação

```powershell
.\\iniciar.bat
```

Prepara o ambiente virtual e abre o menu.

### 7.2. Instalar dependências

```powershell
.\\iniciar.bat --instalar
```

### 7.3. Executar a suíte pelo BAT

```powershell
.\\iniciar.bat --testes
```

### 7.4. Executar todos os testes com detalhes no ambiente virtual

```powershell
.\\.venv\\Scripts\\python.exe -m pytest -v
```

### 7.5. Testes individuais no Windows

```powershell
.\\.venv\\Scripts\\python.exe -m pytest tests/test_risco.py -v
```

Substitua o nome do arquivo por qualquer um dos oito arquivos listados no passo 5.

### 7.6. Verificar formatação com Black

```powershell
.\\.venv\\Scripts\\python.exe -m black --check .
```

Apenas verifica; não reformata o código.

### 7.7. Verificar estilo com Flake8

```powershell
.\\.venv\\Scripts\\python.exe -m pip install flake8
```


```powershell
.\\.venv\\Scripts\\python.exe -m flake8
```

Análise estática e regras de estilo. O Flake8 não consta no requirements-dev.txt; é instalado separadamente no CI.

### 7.8. Validar Docker Compose (local, com Docker disponível)

```powershell
docker compose config --quiet
```

Valida a configuração sem iniciar serviços. Execute na raiz do código.

## 8. GitHub Actions — evidências de CI

- [Histórico de execuções](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/actions)
- [Pipeline no commit da entrega](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/blob/bb40a384/.github/workflows/verificar.yml)
- [Arquivos de teste](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/tree/bb40a384/tests)

O pipeline possui testes e estilo em Linux, smoke test Docker (imagem, Compose, porta, saúde, autenticação, OpenAPI e auditoria) e testes Windows incluindo BAT. O smoke test é executado em ambiente isolado de CI; não recrie a instância da UFU para repeti-lo.

## 9. Encerrar a demonstração

Após sair do menu, confirme novamente a atividade:

```sh
sudo docker ps --filter name=trab02_2026_2_12621cbs217
```


```sh
curl -fsS http://127.0.0.1:2217/saude
```

Desconecte:

```sh
exit
```

Isso encerra a sessão SSH, não o contêiner.

## Cola rápida

1. SSH.
2. Docker ps.
3. Docker inspect.
4. Curl /saude.
5. Volume e JSON.
6. Docker exec para abrir o menu.
7. Pytest -v (dependências já preparadas).
8. GitHub Actions.
9. Confirmar saúde e sair.

**Não use stop, restart, rm, compose down, build ou prune na instância da entrega.** Se o contêiner não estiver ativo, consulte primeiro docker ps -a com o filtro do passo 2 e investigue. Não presuma resultados sem executar os comandos.

Referência: [documentação de implantação no commit bb40a384](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/blob/bb40a384/docs/implantacao-2217.md). Os comandos foram organizados com base no código e pipeline desse commit; a execução no servidor ainda deve ser conferida.
