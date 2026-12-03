# Trabalho 2 — Demonstração técnica

**Inventário de Ativos e Vulnerabilidades | UFU | 2026/2**

## 1. Comandos essenciais

### 1.1. Acesso ao servidor

```powershell
ssh 12621CBS217@10.0.99.150
```

### 1.2. Container e tempo de atividade

```bash
sudo docker ps --filter name=trab02_2026_2_12621cbs217
```

### 1.3. Saúde e tempo de atividade da aplicação

```bash
curl http://127.0.0.1:2217/saude
```

### 1.4. Início, reinicializações e saúde do container

```bash
sudo docker inspect -f '{{.State.StartedAt}} | Reinicios: {{.RestartCount}} | {{.State.Health.Status}}' trab02_2026_2_12621cbs217
```

### 1.5. Interface interativa

```bash
sudo docker exec -it trab02_2026_2_12621cbs217 python app.py
```

### 1.6. Interface com dependências de testes

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python app.py
```

### 1.7. Todos os testes automatizados

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest -v
```

Os itens 1.6 e 1.7 pressupõem que as dependências de desenvolvimento estejam disponíveis (seção 2). Encerre a interface pelo menu antes de executar outro comando no terminal.

---

## 2. Preparação dos testes

Instalação das dependências de desenvolvimento, caso ainda não estejam disponíveis. Requer acesso ao índice de pacotes e não reinicia o container.

```bash
sudo docker exec -it trab02_2026_2_12621cbs217 python -m pip install --target /tmp/inventario-testes -r /app/requirements-dev.txt
```

Verificação das bibliotecas:

```bash
sudo docker exec -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -c "import pytest,numpy; print('Pytest:',pytest.__version__,'NumPy:',numpy.__version__)"
```

---

## 3. Persistência dos dados

Identificação do volume associado ao diretório de dados da aplicação.

```bash
sudo docker inspect -f '{{range .Mounts}}{{.Type}} {{.Name}} -> {{.Destination}}{{println}}{{end}}' trab02_2026_2_12621cbs217
```

Verificação do arquivo JSON persistente:

```bash
sudo docker exec trab02_2026_2_12621cbs217 ls -lh /app/dados/inventario.json
```

A persistência é mantida quando o volume é preservado e reutilizado.

## 4. Verificações complementares

Horário UTC do servidor:

```bash
date -u
```

Identificação da imagem:

```bash
sudo docker inspect -f 'ID={{.Id}} Imagem={{.Config.Image}} SHA={{.Image}}' trab02_2026_2_12621cbs217
```

Testes resumidos:

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python app.py --testes
```

Listagem dos testes sem execução:

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest --collect-only -q
```


## 5. Testes por componente

Cada arquivo pode ser executado independentemente.

### 5.1. Inventário

Operações e regras de negócio do inventário.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_inventario.py -v
```

### 5.2. Cálculo de risco

Matrizes, dependências e cálculo de risco.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_risco.py -v
```

### 5.3. Conferência matemática com NumPy

Comparação independente dos resultados matemáticos.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_conferencia_numpy.py -v
```

### 5.4. Extensibilidade

Novos tipos e expansão do sistema.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_extensibilidade.py -v
```

### 5.5. Interface interativa

Menus e comportamento da interface.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_interface_rica.py -v
```

### 5.6. Serviço HTTP

Funcionamento do serviço e da API.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_servico.py -v
```

### 5.7. Auditoria

Registro de acessos e comportamento da auditoria.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_auditoria.py -v
```

### 5.8. Autenticação e proteção

Credenciais, rotas protegidas e respostas HTTP.

```bash
sudo docker exec -it -e PYTHONPATH=/tmp/inventario-testes trab02_2026_2_12621cbs217 python -m pytest tests/test_barreiras.py -v
```

## 6. API e auditoria

### 6.1. Contrato OpenAPI

```bash
curl -fsS http://127.0.0.1:2217/openapi.json
```

### 6.2. Controle de acesso

Consulta sem credencial a uma rota protegida. O código esperado é HTTP 401; a consulta pode gerar registro de auditoria.

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:2217/v1/ativos
```

### 6.3. Logs do serviço

Últimos 20 registros do contêiner.

```bash
sudo docker logs --tail 20 trab02_2026_2_12621cbs217
```

## 7. Execução local e qualidade do código

Comandos para Windows, executados na raiz do repositório do código.

### 7.1. Obtenção do código (se ainda não estiver disponível)

```powershell
git clone https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades.git
```


```powershell
cd inventario-ativos-vulnerabilidades
```

### 7.2. Instalação e execução

```powershell
.\iniciar.bat --instalar
```


```powershell
.\iniciar.bat
```

### 7.3. Testes no Windows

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

### 7.4. Formatação — Black

```powershell
.\.venv\Scripts\python.exe -m black --check .
```

### 7.5. Análise estática — Flake8

```powershell
.\.venv\Scripts\python.exe -m pip install flake8
```


```powershell
.\.venv\Scripts\python.exe -m flake8
```

### 7.6. Validação do Docker Compose

```powershell
docker compose config --quiet
```

Verifica a configuração local sem iniciar ou recriar serviços.

## 8. Integração contínua

O pipeline automatizado verifica testes em Linux e Windows, estilo, formatação, construção da imagem Docker e disponibilidade da API em ambiente isolado.

- [Execuções do GitHub Actions](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/actions)
- [Configuração do pipeline](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/blob/bb40a384/.github/workflows/verificar.yml)
- [Código dos testes](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/tree/bb40a384/tests)
- [Documentação de implantação](https://github.com/matheus-moreli/inventario-ativos-vulnerabilidades/blob/bb40a384/docs/implantacao-2217.md)

## 9. Verificação final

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


