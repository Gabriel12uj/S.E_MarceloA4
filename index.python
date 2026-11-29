class SistemaEspecialistaOficina:
    """
    Aqui definimos o propósito do nosso sistema especialista para a apresentação:
    - Empresa / Segmento: Auto Oficina (Prestação de Serviços — Oficina Mecânica).
    - Problema de negócio: fazer a triagem inicial dos sintomas que o cliente
      relata sobre o carro e sugerir orientações antes de passar pelo mecânico.
    """
# Aqui inicia o programa
    def __init__(self):
        # Nome da oficina e o tipo de serviço que ela presta
        self.empresa = "Auto Oficina — Prestação de Serviços (Oficina Mecânica)"
        # Resumo do problema que o sistema ajuda a resolver no dia a dia
        self.problema_negocio = (
            "Triagem inicial de problemas automotivos e direcionamento de "
            "recomendações técnicas a partir dos sintomas informados."
        )

        # Guarda as respostas do usuário (True para 's', False para 'n')
        self.fatos = {}
        # Guarda o passo a passo de como o sistema chegou às conclusões (módulo de explicação)
        self.raciocinio = []
        # Guarda os diagnósticos e recomendações finais que vão aparecer na tela
        self.conclusoes = []
        # Guarda os códigos das regras que foram disparadas (ex.: R01, R04, R21)
        self.regras_ativadas = []
        # Carrega todas as regras da base de conhecimento logo ao criar o objeto
        self.regras = self._carregar_regras()

    def _carregar_regras(self):
        # Aqui ficam 20 regras de falhas possíveis (R01 a R20).
        # Se nenhuma delas bater com os sintomas, a regra R21 entra como fallback/exceção.
        return [
            # --- Quando o motor não liga (regras R01 a R03) ---
            {
                "id": "R01",
                # Só ativa se o motor não liga E as luzes do painel não acendem
                "condicao": lambda f: not f["motor_liga"] and not f["luzes_paineis"],
                "fatos_desc": "motor_liga=False, luzes_paineis=False",
                "diagnostico": "Possível falha de alimentação elétrica (motor não liga e painel apagado).",
                "recomendacao": "Verificar carga/bornes da bateria, cabos e conexões elétricas.",
            },
            {
                "id": "R02",
                # Motor não liga, painel acende, mas faz aquele barulhinho rápido de 'tec-tec'
                "condicao": lambda f: not f["motor_liga"] and f["luzes_paineis"] and f["barulho_tec_tec"],
                "fatos_desc": "motor_liga=False, luzes_paineis=True, barulho_tec_tec=True",
                "diagnostico": "Possível falha na partida ou bateria fraca sob carga (ruído 'tec-tec').",
                "recomendacao": "Testar a bateria sob carga e inspecionar motor de partida e conexões.",
            },
            {
                "id": "R03",
                # Motor não liga, painel acende e não faz barulho de 'tec-tec'
                "condicao": lambda f: not f["motor_liga"] and f["luzes_paineis"] and not f["barulho_tec_tec"],
                "fatos_desc": "motor_liga=False, luzes_paineis=True, barulho_tec_tec=False",
                "diagnostico": "Possível falha no circuito de ignição, fusíveis ou motor de partida sem acionamento.",
                "recomendacao": "Verificar fusíveis/relés, circuito de ignição e motor de partida.",
            },

            # --- Quando o motor liga: sistema de freios e arrefecimento (regras R04 a R06) ---
            {
                "id": "R04",
                # Motor liga e há chiado ou rangido ao frear
                "condicao": lambda f: f["motor_liga"] and f["barulho_freio"],
                "fatos_desc": "motor_liga=True, barulho_freio=True",
                "diagnostico": "Possível desgaste no sistema de freios (chiado ou rangido ao frear).",
                "recomendacao": "Inspecionar pastilhas, discos e demais componentes de frenagem.",
            },
            {
                "id": "R05",
                # Motor esquenta demais, mas não aparece vazamento de fluido
                "condicao": lambda f: f["motor_liga"] and f["superaquecimento"] and not f["vazamento_fluido"],
                "fatos_desc": "motor_liga=True, superaquecimento=True, vazamento_fluido=False",
                "diagnostico": "Risco de superaquecimento do motor sem vazamento visível imediato.",
                "recomendacao": "Encostar em local seguro, desligar o motor e verificar ventoinha, termostato e nível do fluido (jamais abrir reservatório quente).",
            },
            {

                "id": "R06",
                # Motor esquenta demais E há indício de vazamento de fluido
                "condicao": lambda f: f["motor_liga"] and f["superaquecimento"] and f["vazamento_fluido"],
                "fatos_desc": "motor_liga=True, superaquecimento=True, vazamento_fluido=True",
                "diagnostico": "Superaquecimento do motor associado a possível vazamento no sistema de arrefecimento.",
                "recomendacao": "Desligar o veículo com segurança, não rodar e acionar guincho/oficina para teste de estanqueidade.",
            },

            # --- Quando o motor liga: injeção eletrônica e aceleração (regras R07 a R10) ---
            {
                "id": "R07",
                # Luz de injeção acesa junto com engasgos ou perda de força ao acelerar
                "condicao": lambda f: f["motor_liga"] and f["luz_injecao"] and f["falha_aceleracao"],
                "fatos_desc": "motor_liga=True, luz_injecao=True, falha_aceleracao=True",
                "diagnostico": "Falha em gerenciamento do motor/injeção com perda de desempenho ou engasgos.",
                "recomendacao": "Realizar diagnóstico com scanner automotivo para leitura dos códigos de falha (DTC).",
            },
            {
                "id": "R08",
                # Luz de injeção acesa no painel, porém sem falha perceptível na aceleração
                "condicao": lambda f: f["motor_liga"] and f["luz_injecao"] and not f["falha_aceleracao"],
                "fatos_desc": "motor_liga=True, luz_injecao=True, falha_aceleracao=False",
                "diagnostico": "Alerta registrado na injeção eletrônica sem perda aparente de força no momento.",
                "recomendacao": "Verificar códigos de falha com scanner automotivo para evitar agravamento.",
            },
            {
                "id": "R09",
                # Carro falha ao acelerar, mas a luz de injeção não está acesa
                "condicao": lambda f: f["motor_liga"] and not f["luz_injecao"] and f["falha_aceleracao"],
                "fatos_desc": "motor_liga=True, luz_injecao=False, falha_aceleracao=True",
                "diagnostico": "Falha de aceleração/resposta sem luz de injeção acesa (possível combustível, velas, bobinas ou admissão).",
                "recomendacao": "Verificar sistema de ignição, alimentação de combustível e filtro de ar/combustível.",
            },
            {
                "id": "R10",
                # Falha na aceleração junto com fumaça anormal saindo pelo escapamento
                "condicao": lambda f: f["motor_liga"] and f["falha_aceleracao"] and f["fumaca_escapamento"],
                "fatos_desc": "motor_liga=True, falha_aceleracao=True, fumaca_escapamento=True",
                "diagnostico": "Falha de desempenho acompanhada de fumaça no escapamento (possível queima irregular ou óleo/mistura).",
                "recomendacao": "Agendar avaliação mecânica breve e verificar níveis de óleo e fluido de arrefecimento.",
            },

            # --- Quando o motor liga: suspensão, direção e fumaça (regras R11 a R14) ---
            {
                "id": "R11",
                # Batidas ou estalos ao passar por buracos indicam possível desgaste na suspensão
                "condicao": lambda f: f["motor_liga"] and f["barulho_suspensao"],
                "fatos_desc": "motor_liga=True, barulho_suspensao=True",
                "diagnostico": "Possível folga ou desgaste na suspensão (batidas ou estalos em buracos).",
                "recomendacao": "Inspecionar amortecedores, buchas, pivôs, bieletas e terminais.",
            },
            {
                "id": "R12",
                # Vibração anormal no volante ou direção
                "condicao": lambda f: f["motor_liga"] and f["vibracao_direcao"],
                "fatos_desc": "motor_liga=True, vibracao_direcao=True",
                "diagnostico": "Possível desbalanceamento de rodas, desalinhamento ou desgaste em pneus/suspensão.",
                "recomendacao": "Realizar balanceamento, alinhamento e inspeção de pneus e rodas.",
            },
            {
                "id": "R13",
                # Junta barulho de suspensão e vibração na direção ao mesmo tempo
                "condicao": lambda f: f["motor_liga"] and f["barulho_suspensao"] and f["vibracao_direcao"],
                "fatos_desc": "motor_liga=True, barulho_suspensao=True, vibracao_direcao=True",
                "diagnostico": "Combinação de ruído na suspensão e vibração na direção (maior chance de folga estrutural/pneus).",
                "recomendacao": "Priorizar inspeção completa de suspensão, direção, rodas e pneus.",
            },
            {
                "id": "R14",
                # Sai fumaça do escapamento, mesmo sem o carro falhar ao acelerar
                "condicao": lambda f: f["motor_liga"] and f["fumaca_escapamento"] and not f["falha_aceleracao"],
                "fatos_desc": "motor_liga=True, fumaca_escapamento=True, falha_aceleracao=False",
                "diagnostico": "Presença de fumaça no escapamento mesmo sem falha evidente na aceleração.",
                "recomendacao": "Observar cor da fumaça e verificar nível de óleo lubrificante e sistema de exaustão.",
            },

            # --- Quando o motor liga: carga elétrica, ar-condicionado, odores e vazamentos (regras R15 a R20) ---
            {
                "id": "R15",
                # Luz da bateria continua acesa mesmo depois que o motor já ligou
                "condicao": lambda f: f["motor_liga"] and f["luz_bateria"],
                "fatos_desc": "motor_liga=True, luz_bateria=True",
                "diagnostico": "Possível falha no sistema de carga (alternador, correia do alternador ou regulador de tensão).",
                "recomendacao": "Testar tensão de carga do alternador e inspecionar correia e conexões.",
            },
            {
                "id": "R16",
                # Ar-condicionado com falha ou cheiro irregular, sem cheiro de queimado
                "condicao": lambda f: f["motor_liga"] and f["ar_condicionado_falha"] and not f["odor_queimado"],
                "fatos_desc": "motor_liga=True, ar_condicionado_falha=True, odor_queimado=False",
                "diagnostico": "Funcionamento irregular do ar-condicionado (falta de refrigeração ou odor de mofo/filtro).",
                "recomendacao": "Verificar filtro de cabine, gás refrigerante/vazamentos e compressor.",
            },
            {
                "id": "R17",
                # Cheiro de queimado sem sinal de vazamento de fluido
                "condicao": lambda f: f["motor_liga"] and f["odor_queimado"] and not f["vazamento_fluido"],
                "fatos_desc": "motor_liga=True, odor_queimado=True, vazamento_fluido=False",
                "diagnostico": "Odor de queimado relatado (pode envolver atrito de freio/embreagem ou componente elétrico).",
                "recomendacao": "Verificar freios, embreagem e chicotes/componentes elétricos próximos a fontes de calor.",
            },
            {
                "id": "R18",
                # Cheiro de queimado junto com vazamento de fluido (situação de maior atenção)
                "condicao": lambda f: f["motor_liga"] and f["odor_queimado"] and f["vazamento_fluido"],
                "fatos_desc": "motor_liga=True, odor_queimado=True, vazamento_fluido=True",
                "diagnostico": "Odor de queimado com indício de vazamento (risco de fluido caindo sobre parte quente).",
                "recomendacao": "Interromper o uso por precaução e realizar inspeção imediata de vazamentos e fiação.",
            },
            {
                "id": "R19",
                # Há vazamento de fluido, mas sem superaquecimento nem cheiro de queimado
                "condicao": lambda f: f["motor_liga"] and f["vazamento_fluido"] and not f["superaquecimento"] and not f["odor_queimado"],
                "fatos_desc": "motor_liga=True, vazamento_fluido=True, superaquecimento=False, odor_queimado=False",
                "diagnostico": "Possível vazamento de fluido (óleo, arrefecimento, direção ou freio) sem superaquecimento imediato.",
                "recomendacao": "Identificar o tipo e a origem do vazamento na oficina e completar níveis apenas com especificação correta.",
            },
            {
                "id": "R20",
                # Problema na carga elétrica (luz da bateria) junto com falha no ar-condicionado
                "condicao": lambda f: f["motor_liga"] and f["luz_bateria"] and f["ar_condicionado_falha"],
                "fatos_desc": "motor_liga=True, luz_bateria=True, ar_condicionado_falha=True",
                "diagnostico": "Falha no sistema de carga afetando também o acionamento/desempenho do ar-condicionado.",
                "recomendacao": "Verificar correia acessória, alternador e alimentação elétrica do compressor/ventilação.",
            },
        ]

    # --- Coleta e validação das respostas do usuário ---
    def _ler_sn(self, pergunta):
        # Fica repetindo até o usuário digitar 's' ou 'n' (não importa maiúscula ou espaço extra)
        while True:
            r = input(pergunta).strip().lower()
            if r in ("s", "n"):
                # Retorna True se digitou 's', ou False se digitou 'n'
                return r == "s"
            # Se digitou algo inválido (tipo "talvez" ou número), avisa e pergunta de novo
            print("[!] Entrada inválida. Digite apenas 'S' (Sim) ou 'N' (Não).")

    def coletar_informacoes(self):
        # Mostra o cabeçalho com a empresa e o objetivo antes de começar as perguntas
        print("\n" + "=" * 62)
        print(f"EMPRESA: {self.empresa}\nOBJETIVO: {self.problema_negocio}")
        print("=" * 62 + "\nResponda com S (Sim) ou N (Não).\n")

        # Pergunta inicial: define se vamos investigar falha na partida ou carro funcionando
        self.fatos["motor_liga"] = self._ler_sn("1. O motor do veículo consegue ligar? (s/n): ")
        if not self.fatos["motor_liga"]:
            # Se o motor não liga, faz só as perguntas de painel/luzes e barulho 'tec-tec'
            self.fatos["luzes_paineis"] = self._ler_sn("2. As luzes do painel e faróis acendem? (s/n): ")
            self.fatos["barulho_tec_tec"] = self._ler_sn("3. Há barulho rápido de 'tec-tec' ao tentar ligar? (s/n): ")
            # Sai da função aqui, pois não faz sentido perguntar sintomas de carro rodando
            return

        # Se o motor liga, prepara as perguntas dos demais sintomas do veículo
        perguntas = {
            "barulho_freio": "2. Há chiado ou rangido ao pisar no freio? (s/n): ",
            "superaquecimento": "3. A temperatura do motor está muito alta? (s/n): ",
            "luz_injecao": "4. A luz de injeção está acesa no painel? (s/n): ",
            "falha_aceleracao": "5. O veículo engasga ou perde força ao acelerar? (s/n): ",
            "barulho_suspensao": "6. Há batidas ou estalos ao passar por buracos? (s/n): ",
            "vibracao_direcao": "7. Há vibração anormal no volante/direção? (s/n): ",
            "fumaca_escapamento": "8. Há fumaça anormal saindo pelo escapamento? (s/n): ",
            "luz_bateria": "9. A luz da bateria permanece acesa com o motor ligado? (s/n): ",
            "ar_condicionado_falha": "10. O ar-condicionado não gela ou apresenta odor irregular? (s/n): ",
            "odor_queimado": "11. Há cheiro de queimado no veículo? (s/n): ",
            "vazamento_fluido": "12. Há sinais de vazamento de fluido embaixo ou no motor? (s/n): ",
        }
        # Percorre cada pergunta, valida a resposta e salva no dicionário de fatos
        for chave, texto in perguntas.items():
            self.fatos[chave] = self._ler_sn(texto)

    # --- Motor de inferência (encadeamento para frente) e explicação ---
    def _registrar(self, regra_id, fatos_desc, diagnostico, recomendacao):
        # Anota qual regra disparou
        self.regras_ativadas.append(regra_id)
        # Monta o texto final que será exibido como diagnóstico e recomendação
        self.conclusoes.append(f"[{regra_id}] {diagnostico}\n    Recomendação: {recomendacao}")
        # Registra no log como aquela conclusão foi alcançada a partir dos fatos
        self.raciocinio.append(
            f"Regra {regra_id} ativada por ({fatos_desc}) -> {diagnostico} | Recomendação: {recomendacao}"
        )

    def executar_inferencia(self):
        # Registra o ponto de partida do encadeamento para frente: todos os fatos coletados
        self.raciocinio.append(
        "Encadeamento para frente com fatos: " + ", ".join(f"{k}={v}" for k, v in self.fatos.items())            
        )
        # Testa cada regra da base; se a condição der True, registra a regra
        for regra in self.regras:
            if regra["condicao"](self.fatos):
                self._registrar(regra["id"], regra["fatos_desc"], regra["diagnostico"], regra["recomendacao"])

        # Se nenhuma das regras R01-R20 foi ativada, aciona a regra R21 (caso sem falha específica)
        if not self.conclusoes:
            self._registrar(
                "R21",
                "nenhuma regra R01-R20 ativada",
                "Não foi possível concluir um diagnóstico específico com as informações fornecidas.",
                "Manter a manutenção preventiva e, se houver comportamento atípico, fazer avaliação presencial.",
            )

    # --- Exibição dos resultados e tratamento de erros ---
    def exibir_resultado_e_explicacao(self):
        # Mostra primeiro as conclusões e recomendações para o usuário/atendente
        print("\n" + "=" * 62 + "\nCONCLUSÕES E RECOMENDAÇÕES\n" + "=" * 62)
        for item in self.conclusoes:
            print(f"\n• {item}")

        # Em seguida, mostra o "por que/como": quais regras rodaram e qual foi o raciocínio
        print("\n" + "=" * 62 + "\nEXPLICAÇÃO DO RACIOCÍNIO (COMO E POR QUE)\n" + "=" * 62)
        print("Regras ativadas:", ", ".join(self.regras_ativadas))
        for passo in self.raciocinio:
            print(f"  - {passo}")

        # Reforça que é uma triagem inicial e não substitui o diagnóstico do mecânico
        print("\nObservação: triagem inicial; o diagnóstico definitivo requer avaliação técnica.")

    def rodar(self):
        # Usa try/except para evitar que o programa quebre feio se ocorrer algum erro ou interrupção
        try:
            self.coletar_informacoes()
            self.executar_inferencia()
            self.exibir_resultado_e_explicacao()
        except KeyboardInterrupt:
            # Caso a pessoa aperte Ctrl + C durante a execução
            print("\n\n[!] Execução interrompida pelo usuário.")
        except Exception as erro:
            # Captura qualquer erro inesperado e mostra uma mensagem amigável
            print(f"\n[ERRO] Falha inesperada: {erro}")


# Garante que o sistema só rode quando executarmos este arquivo diretamente
if __name__ == "__main__":
    SistemaEspecialistaOficina().rodar()
