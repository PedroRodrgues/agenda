import datetime
agenda = []
def adicionar_tarefa():
    titulo = input("Título da tarefa: ")
    descricao = input("Descrição da tarefa: ")
    data_str = input("Data da tarefa (AAAA-MM-DD): ")
    data = datetime.datetime.strptime(data_str, "%Y-%m-%d").date()
    
  tarefa = {
        "titulo": titulo,
        "descricao": descricao,
        "data": data
    }
    
  agenda.append(tarefa)
    print("Tarefa adicionada com sucesso!\n")
def listar_tarefas():
    if not agenda:
        print("A agenda está vazia.\n")
        return
        for i, tarefa in enumerate(agenda, start=1):
        print(f"{i}. {tarefa['titulo']} - {tarefa['descricao']} - {tarefa['data']}")
    print()
def tarefas_proximas():
    hoje = datetime.date.today()
    proximas = [t for t in agenda if 0 <= (t['data'] - hoje).days <= 7]
    
  if not proximas:
        print("Não há tarefas nos próximos 7 dias.\n")
        return
    
  print("Tarefas próximas:")
    for t in proximas:
        print(f"- {t['titulo']} em {t['data']}")
    print()
def menu():
    while True:
        print("1. Adicionar tarefa")
        print("2. Listar tarefas")
        print("3. Tarefas próximas")
        print("4. Sair")
        escolha = input("Escolha uma opção: ")
        if escolha == "1":
            adicionar_tarefa()
        elif escolha == "2":
            listar_tarefas()
        elif escolha == "3":
            tarefas_proximas()
        elif escolha == "4":
            print("Saindo...")
            break
        else:
            print("Opção inválida.\n")

menu()
