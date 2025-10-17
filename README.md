from automata.fa.dfa import DFA

# Definición del AFD que acepta cadenas con exactamente cuatro '1'
dfa_4_ones = DFA(
    states={'q0', 'q1', 'q2', 'q3', 'q4'},
    input_symbols={'0', '1'},
    transitions={
        'q0': {'0': 'q0', '1': 'q1'},
        'q1': {'0': 'q1', '1': 'q2'},
        'q2': {'0': 'q2', '1': 'q3'},
        'q3': {'0': 'q3', '1': 'q4'},
        'q4': {'0': 'q4', '1': 'q4'}  # Se queda en q4 si hay más de 4 '1'
    },
    initial_state='q0',
    final_states={'q4'}
)

# Cadenas válidas (exactamente 4 unos)
validas = ['1111', '01111', '10111', '11011', '11110']

# Cadenas inválidas (menos o más de 4 unos)
invalidas = ['111', '11111', '0000', '101010', '']

# Verificación de cadenas válidas
print("Cadenas válidas:")
for cadena in validas:
    resultado = dfa_4_ones.accepts_input(cadena)
    print(f"{cadena} → {'Aceptada' if resultado else 'Rechazada'}")

# Verificación de cadenas inválidas
print("\n Cadenas inválidas:")
for cadena in invalidas:
    resultado = dfa_4_ones.accepts_input(cadena)
    print(f"{cadena} → {'Aceptada' if resultado else 'Rechazada'}")
