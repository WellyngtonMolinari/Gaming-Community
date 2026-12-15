# KAG TCPR Kill Tracker

Ferramenta em Python para acompanhar abates e mortes em tempo real em um servidor de **King Arthur's Gold (KAG)**. O script conecta-se ao protocolo TCPR do servidor, interpreta mensagens de eliminações e atualiza estatísticas no Firebase Realtime Database.

Os dados alimentam a demonstração de ranking da comunidade: https://wellyngtonmolinari.github.io/KAGBrasilRanking/

## Requisitos

- Python 3
- Servidor KAG com TCPR habilitado
- Credencial de conta de serviço do Firebase, salva localmente em `credentials/kdatracker-d3c35-firebase-adminsdk-iu4w6-7deaa9be5e.json`
- Dependências: `firebase-admin`

## Configuração

1. Instale a dependência: `pip install firebase-admin`.
2. Configure o TCPR no servidor KAG e confirme o endereço e a porta acessíveis.
3. Coloque o JSON de credenciais do Firebase no diretório `credentials/` deste projeto. Esse arquivo é ignorado pelo Git e não deve ser publicado.
4. Execute a partir da pasta `src`:

```bash
python tcpr_kill_tracker.py <endereco-do-servidor> <porta>
```

O script solicitará a senha TCPR e enviará ao Firebase os totais de kills e deaths e o top 10.

## Observações

- A ferramenta depende da configuração do servidor e do Firebase; não funciona isoladamente.
- Não inclua credenciais de serviço, senhas ou outros segredos no repositório.
- A execução e a integração com o servidor não foram testadas nesta organização.
