def rotina_kaprekar():
    entrada = input("Informe um número de quatro dígitos: ")

    # 1. Validação de tipo: Inteiro e Positivo
    if not entrada.isdigit():
        print("Erro: O valor deve ser um número inteiro e positivo.")
        return

    num_atual = int(entrada)

    # Início do loop da Rotina
    while True:
        # 2. Validação de faixa: 0000 a 9999
        if num_atual < 0 or num_atual > 9999:
            print(f"Erro: O número {num_atual} é inválido (fora da faixa 0000-9999).")
            break

        # Normalizar para 4 dígitos (ex: 21 vira 0021)
        str_num = str(num_atual).zfill(4)
        digitos = [d for d in str_num]

        # 3. Validação de repetição de dígitos
        # Verifica se há 3 ou mais dígitos iguais
        contagem = {d: digitos.count(d) for d in digitos}
        if any(qtd >= 3 for qtd in contagem.values()):
            print(f"Erro: O número {str_num} possui muitos dígitos repetidos.")
            break

        # 4. Construção do NDC (Crescente)
        ndc_str = "".join(sorted(digitos))
        ndc = int(ndc_str)

        # 5. Construção do NDD (Decrescente)
        ndd_str = "".join(sorted(digitos, reverse=True))
        ndd = int(ndd_str)

        # 6. Subtração
        resultado = ndd - ndc

        # Exibição do passo a passo
        print(f"{ndd_str} - {ndc_str} = {resultado}")

        # 8. Condição de parada
        if resultado == 6174:
            print("Constante de Kaprekar (6174) atingida!")
            break
        
        # Caso o resultado seja 0 (ocorre se todos os dígitos forem iguais, 
        # mas a validação de repetição já previne a maioria desses casos)
        if resultado == 0:
            print("O resultado chegou a zero. A rotina não pode continuar.")
            break

        # 7. Iteração: O resultado torna-se o novo número
        num_atual = resultado

# Executar o programa
if __name__ == "__main__":
    rotina_kaprekar()
