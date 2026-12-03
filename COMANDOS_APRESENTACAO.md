# Trabalho 2 — Demonstração técnica

**Inventário de Ativos e Vulnerabilidades | UFU | 2026/2**

Sequência de comandos para demonstrar a implantação, a persistência, a interface interativa e a validação automatizada do sistema. Os comandos no servidor utilizam o contêiner existente, sem interromper o serviço HTTP.

## 1. Acesso ao servidor

Conexão remota via SSH, a partir do PowerShell.

```powershell
ssh 12621CBS217@10.0.99.150
```

## 2. Contêiner e tempo de atividade

Listagem da instância em execução, com imagem, porta, estado e tempo de atividade.

```bash
sudo docker ps --filter name=trab02_2026_2_12621cbs217
```

## 3. Funcionamento contínuo

Horário de início (UTC), estado de execução, contador de reinicializações e saúde do contêiner.

```bash
sudo docker inspect -f 'Inicio: {{.State.StartedAt}} | Ativo: {{.State.Running}} | Reinicios: {{.RestartCount}} | Saude: {{.State.Health.Status}}' trab02_2026_2_12621cbs217
```

Horário atual do servidor para comparação:

```bash
date -u
```

Identificação da instância e da imagem implantada:

```bash
sudo docker inspect -f 'ID={{.Id}} Imagem={{.Config.Image}} SHA={{.Image}}' trab02_2026_2_12621cbs217
```

## 4. Disponibilidade do serviço HTTP

Consulta à rota de saúde na porta 2217.

```bash
curl -fsS http://127.0.0.1:2217/saude
```

## 5. Persistência dos dados

Identificação do volume associado ao diretório de dados da aplicação.

```bash
sudo docker inspect -f '{{range .Mounts}}{{.Type}} {{.Name}} -> {{.Destination}}{{println}}{{end}}' trab02_2026_2_12621cbs217
```

Verificação do arquivo JSON persistente:

```bash
sudo docker exec trab02_2026_2_12621cbs217 ls -lh /app/dados/inventario.json
```

A persistência é mantida quando o volume é preservado e reutilizado.

## 6. Dependências de testes

A imagem de produção contém as dependências de execução. As dependências de desenvolvimento podem ser instaladas separadamente, em um diretório temporário, sem reiniciar o serviço. Esta instalação é necessária apenas quando ainda não realizada e depende de acesso ao índice de pacotes.

```bash
sudo docker exec -it trab02_2026_2_12621cbs217 python -m pip install --target /tmp/inventario-testes -r /app/requirements-dev.txt
```

Verificação das bibliotecas instaladas:

```bash
sudo docker exec -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -c "import pytest,numpy; print('Pytest:',pytest.__version__,'NumPy:',numpy.__version__)"
```

## 7. Interface interativa

Execução da aplicação dentro do contêiner, com acesso às dependências de testes.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python app.py
```

Funcionalidades: equipamentos, vulnerabilidades, dependências, análise matemática e simulações, diagnóstico e testes. A análise de risco utiliza b = F·Mv e (I − A)x = b.

O menu pode ser encerrado sem interromper o serviço HTTP. As simulações permitem avaliar cenários sem gravar alterações na base.

Execução apenas da interface, sem as dependências temporárias:

```bash
sudo docker exec -it trab02_2026_2_12621cbs217 python app.py
```

## 8. Testes automatizados

Após encerrar o menu interativo, execute a suíte diretamente no terminal.

### 8.1. Suíte completa — detalhada

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest -v
```

Exibe cada caso e seu resultado. A validação documentada registrou 101 testes aprovados; a execução atual fornece o resultado atualizado.

### 8.2. Suíte completa — resumida

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python app.py --testes
```

Executa a suíte pelo ponto de entrada da aplicação.

### 8.3. Listagem de casos

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest --collect-only -q
```

Identifica os testes disponíveis sem executá-los.

## 9. Testes por componente

Cada arquivo pode ser executado independentemente.

### 9.1. Inventário

Operações e regras de negócio do inventário.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_inventario.py -v
```

### 9.2. Cálculo de risco

Matrizes, dependências e cálculo de risco.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_risco.py -v
```

### 9.3. Conferência matemática com NumPy

Comparação independente dos resultados matemáticos.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_conferencia_numpy.py -v
```

### 9.4. Extensibilidade

Novos tipos e expansão do sistema.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_extensibilidade.py -v
```

### 9.5. Interface interativa

Menus e comportamento da interface.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_interface_rica.py -v
```

### 9.6. Serviço HTTP

Funcionamento do serviço e da API.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_servico.py -v
```

### 9.7. Auditoria

Registro de acessos e comportamento da auditoria.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_auditoria.py -v
```

### 9.8. Autenticação e proteção

Credenciais, rotas protegidas e respostas HTTP.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_barreiras.py -v
```

## 10. API e auditoria

### 10.1. Contrato OpenAPI

```bash
curl -fsS http://127.0.0.1:2217/openapi.json
```

### 10.2. Controle de acesso

Consulta sem credencial a uma rota protegida. O código esperado é HTTP 401; a consulta pode gerar registro de auditoria.

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:2217/v1/ativos
```

### 10.3. Logs do serviço

Últimos 20 registros do contêiner.

```bash
sudo docker logs --tail 20 trab02_2026_2_12621cbs217
```

## 11. Execução local e qualidade do código

Comandos para Windows, executados na raiz do repositório do código.

### 11.1. Obtenção do código (se ainda não estiver disponível)

```powershell
git clone https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades.git
```


```powershell
cd inventario-ativos-vulnerabilidades
```

### 11.2. Instalação e execução

```powershell
.\iniciar.bat --instalar
```


```powershell
.\iniciar.bat
```

### 11.3. Testes no Windows

```powershell
.\iniciar.bat --testes
```


```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

Exemplo de teste individual:

```powershell
.\.venv\Scripts\python.exe -m pytest tests/test_risco.py -v
```

### 11.4. Formatação — Black

```powershell
.\.venv\Scripts\python.exe -m black --check .
```

### 11.5. Análise estática — Flake8

```powershell
.\.venv\Scripts\python.exe -m pip install flake8
```


```powershell
.\.venv\Scripts\python.exe -m flake8
```

### 11.6. Validação do Docker Compose

```powershell
docker compose config --quiet
```

Verifica a configuração local sem iniciar ou recriar serviços.

## 12. Integração contínua

O pipeline automatizado verifica testes em Linux e Windows, estilo, formatação, construção da imagem Docker e disponibilidade da API em ambiente isolado.

- [Execuções do GitHub Actions](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/actions)
- [Configuração do pipeline](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/blob/bb40a384/.github/workflows/verificar.yml)
- [Código dos testes](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/tree/bb40a384/tests)
- [Documentação de implantação](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/blob/bb40a384/docs/implantacao-2217.md)

## 13. Verificação final

Na sessão SSH do servidor, confirmação de que o contêiner e o serviço permanecem ativos após a demonstração.

```bash
sudo docker ps --filter name=trab02_2026_2_12621cbs217
```


```bash
curl -fsS http://127.0.0.1:2217/saude
```

Encerramento da conexão SSH, sem desligar o contêiner.

```bash
exit
```

