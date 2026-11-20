# Prompt de Instrucao: Sistema para Nutricionistas - Nutri360

**Baseado no projeto Bela360**
**Data:** 05/01/2026

---

# PARTE 1: VISAO GERAL E MODELO DE NEGOCIO ESCALAVEL

## 1.1 Nome: **Nutri360**

## 1.2 Publico-Alvo

### Profissionais que podem usar:
- Nutricionistas autonomos
- Clinicas de nutricao
- Nutricionistas esportivos
- Nutricionistas clinicos
- Nutricionistas hospitalares
- Personal dieters
- Health coaches

### Usuarios do sistema:
- **Nutricionista** - Gestao completa
- **Secretaria/Atendente** - Agendamentos
- **Paciente/Cliente** - App de acompanhamento
- **Equipe multidisciplinar** - Personal, medico, psicologo

---

## 1.3 Modelo de Negocio Escalavel

### Nivel 1: Consulta Individual (1:1)
```
Tradicional:
- Consultas presenciais
- Plano alimentar personalizado
- Retornos mensais
- Limite: tempo do profissional
```

### Nivel 2: Atendimento Online (1:1 escalado)
```
Expansao geografica:
- Teleconsulta
- Pacientes de qualquer lugar
- Plano alimentar digital
- Acompanhamento por app
- Limite: ainda 1:1
```

### Nivel 3: Grupos de Acompanhamento (1:N)
```
Semi-escalavel:
- Grupos de 10-30 pessoas
- Mesmo objetivo (emagrecimento, hipertrofia)
- Encontros semanais em grupo (live)
- Plano base + ajustes individuais
- Comunidade no WhatsApp/Telegram
- Preco mais acessivel
```

### Nivel 4: Programas e Cursos (1:∞)
```
Totalmente escalavel:
- Curso gravado (Desafio 21 dias, etc)
- Programa de emagrecimento
- E-book + plano alimentar generico
- Comunidade de alunos
- Sem limite de participantes
- Receita recorrente
```

### Nivel 5: Assinatura Mensal (1:∞)
```
Receita recorrente:
- Acesso a biblioteca de planos
- Receitas novas toda semana
- Lives semanais Q&A
- Comunidade exclusiva
- Conteudo educacional
- Desconto em consultas 1:1
```

### Nivel 6: Franquia/Licenciamento
```
Multiplicacao:
- Outros nutris usam seu metodo
- Marca propria
- Treinamento certificado
- Split de receita
```

---

## 1.4 Proposta de Valor do Sistema

O Nutri360 permite ao nutricionista:
1. **Atender mais pacientes** com menos tempo
2. **Escalar para grupos e cursos** sem perder qualidade
3. **Automatizar tarefas repetitivas** (lembretes, planos)
4. **Engajar pacientes** entre consultas
5. **Criar receita recorrente** com assinaturas
6. **Ter dados para tomada de decisao**

---

# PARTE 2: MODULOS DO SISTEMA

## 2.1 Modulo: Cadastro de Pacientes (CRM)

```
Dados Pessoais:
- Nome completo
- CPF
- Data de nascimento
- Sexo
- Email
- Telefone/WhatsApp
- Endereco

Dados Profissionais:
- Profissao
- Rotina de trabalho
- Horario de almoco
- Viaja frequentemente?

Dados de Saude:
- Patologias (diabetes, hipertensao, etc)
- Alergias alimentares
- Intolerancias (lactose, gluten)
- Medicamentos em uso
- Cirurgias previas (bariatrica, etc)
- Historico familiar
- Fumante/Etilista
- Qualidade do sono
- Nivel de estresse

Objetivos:
- Objetivo principal (emagrecer, ganhar massa, saude)
- Peso desejado
- Prazo desejado
- Motivacao
- Tentativas anteriores

Preferencias Alimentares:
- Alimentos que gosta
- Alimentos que nao gosta
- Restricoes religiosas/eticas (vegano, kosher)
- Horarios das refeicoes
- Come fora frequentemente?
- Quem prepara as refeicoes?
- Orcamento para alimentacao

Historico:
- Consultas anteriores
- Evolucao de peso
- Planos anteriores
- Exames
```

## 2.2 Modulo: Avaliacao Nutricional

```
Anamnese:
- Questionario completo
- Recordatorio 24h
- Frequencia alimentar
- Sinais e sintomas
- Habitos intestinais
- Ingestao hidrica

Antropometria:
- Peso atual
- Altura
- IMC calculado
- Circunferencias (cintura, quadril, braco, coxa)
- Dobras cutaneas
- % de gordura
- Massa magra
- Massa gorda
- Agua corporal
- Idade metabolica
- Taxa metabolica basal

Bioimpedancia:
- Integracao com balancas (InBody, Tanita, Omron)
- Historico de medicoes
- Graficos de evolucao
- Comparativo entre datas

Exames Laboratoriais:
- Upload de resultados
- Interpretacao automatica
- Alertas de valores alterados
- Historico comparativo
- Glicemia, colesterol, triglicerides, etc

Calculo de Necessidades:
- GET (Gasto Energetico Total)
- TMB (Taxa Metabolica Basal)
- Fator atividade
- Macros calculados (proteina, carbo, gordura)
- Distribuicao por refeicao
```

## 2.3 Modulo: Plano Alimentar

```
Criacao do Plano:
- Template base ou do zero
- Definir refeicoes (cafe, lanche, almoco, etc)
- Horarios das refeicoes
- Calorias por refeicao
- Macros por refeicao

Opcoes de Refeicao:
- Multiplas opcoes por refeicao
- Equivalencias (trocar frango por peixe)
- Substituicoes permitidas
- Receitas vinculadas

Alimentos:
- Banco de alimentos (TACO, IBGE)
- Alimentos customizados
- Medidas caseiras (1 colher, 1 xicara)
- Porcoes em gramas
- Informacao nutricional completa

Geracao de Documentos:
- PDF personalizado (logo, cores)
- Lista de compras automatica
- Cardapio semanal
- Receitas incluidas
- Versao para impressao
- Versao para app

Planos Pre-definidos:
- Templates por objetivo
- Low carb
- Cetogenica
- Mediterranea
- Vegetariana/Vegana
- Para diabeticos
- Pos-bariatrica
```

## 2.4 Modulo: Receitas

```
Cadastro de Receitas:
- Nome
- Categoria (cafe, almoco, jantar, sobremesa)
- Tempo de preparo
- Rendimento (porcoes)
- Dificuldade
- Foto

Ingredientes:
- Lista de ingredientes
- Quantidades
- Informacao nutricional calculada
- Custo estimado

Modo de Preparo:
- Passo a passo
- Fotos dos passos
- Video (link YouTube)

Tags:
- Low carb
- Sem gluten
- Sem lactose
- Vegana
- Fit
- Rapida (< 15min)
- Economica

Compartilhamento:
- Receitas publicas (todos pacientes)
- Receitas privadas (paciente especifico)
- Receitas da comunidade
```

## 2.5 Modulo: Acompanhamento do Paciente

```
Diario Alimentar:
- Registro pelo app
- Foto das refeicoes
- Horario
- Local (casa, restaurante)
- Humor
- Nivel de fome
- Aderencia ao plano

Registro de Peso:
- Pesagem diaria/semanal
- Grafico de evolucao
- Meta visual
- Alertas de desvio

Registro de Medidas:
- Circunferencias periodicas
- Fotos de progresso
- Comparativo visual

Registro de Agua:
- Copos de agua
- Meta diaria
- Lembretes

Registro de Exercicios:
- Tipo de exercicio
- Duracao
- Integracao com apps (Strava, Apple Health)

Check-in Semanal:
- Questionario rapido
- Como foi a semana?
- Dificuldades
- O que funcionou
- Nota de 1-10

Sintomas:
- Registro de sintomas
- Correlacao com alimentacao
- Historico
```

## 2.6 Modulo: Agenda e Consultas

```
Tipos de Consulta:
- Primeira consulta (mais longa)
- Retorno
- Avaliacao rapida
- Teleconsulta
- Consulta em grupo
- Consulta de emergencia

Agendamento:
- Calendario visual
- Horarios disponiveis
- Duracao por tipo
- Bloqueio de horarios
- Agendamento online pelo paciente

Teleconsulta:
- Integracao com Zoom/Google Meet
- Sala propria de video
- Gravacao (com permissao)
- Compartilhamento de tela

Lembretes:
- WhatsApp automatico
- 24h antes
- 2h antes
- Link da teleconsulta

Prontuario:
- Anotacoes da consulta
- Evolucao
- Condutas
- Proximos passos
```

## 2.7 Modulo: Grupos e Programas

```
Criar Grupo:
- Nome do grupo
- Objetivo (emagrecimento, hipertrofia)
- Data inicio/fim
- Vagas
- Preco
- Descricao

Conteudo do Programa:
- Modulos/Semanas
- Video aulas
- PDFs
- Plano alimentar base
- Tarefas/Desafios
- Quiz/Provas

Comunidade:
- Chat do grupo
- Feed de postagens
- Fotos de progresso
- Ranking de engajamento
- Premios/Badges

Lives:
- Agendamento de lives
- Q&A ao vivo
- Gravacao disponivel
- Notificacao automatica

Gamificacao:
- Pontos por atividade
- Sequencia de dias (streak)
- Desafios semanais
- Ranking
- Premios
```

## 2.8 Modulo: Assinatura/Planos

```
Planos de Assinatura:
- Mensal
- Trimestral
- Anual
- Diferentes niveis (Basic, Pro, VIP)

Beneficios por Nivel:
Basic:
- Acesso ao app
- Receitas
- Diario alimentar

Pro:
- Tudo do Basic
- Planos alimentares
- Lives semanais
- Comunidade

VIP:
- Tudo do Pro
- 1 consulta/mes
- WhatsApp direto
- Prioridade

Gestao de Assinaturas:
- Cobranca automatica (Stripe, PagSeguro)
- Cancelamento
- Upgrade/Downgrade
- Metricas de churn
```

## 2.9 Modulo: Financeiro

```
Pagamentos:
- Consultas avulsas
- Pacotes de consultas
- Assinaturas
- Cursos/Programas

Formas de Pagamento:
- PIX
- Cartao credito
- Boleto
- Parcelamento

Relatorios:
- Faturamento mensal
- Por tipo de servico
- Por paciente
- Inadimplencia
- Previsao de receita (recorrente)

Notas Fiscais:
- Emissao automatica
- Integracao com sistemas
```

## 2.10 Modulo: Marketing e Comunicacao

```
Campanhas:
- Novos leads
- Reativacao
- Aniversario
- Promocoes

WhatsApp:
- Lembretes automaticos
- Envio de plano
- Motivacao diaria
- Dicas nutricionais

Email Marketing:
- Newsletter
- Conteudo educativo
- Promocoes

Redes Sociais:
- Agendamento de posts
- Templates de conteudo
- Metricas

Indicacao:
- Programa de indicacao
- Desconto para quem indica
- Desconto para indicado
- Tracking de indicacoes
```

## 2.11 Modulo: App do Paciente

```
Funcionalidades:
- Login seguro
- Ver plano alimentar
- Diario alimentar (fotos)
- Registro de peso/medidas
- Registro de agua
- Receitas
- Mensagens com nutri
- Agendar consulta
- Historico de evolucao
- Lembretes de refeicao
- Comunidade (se em grupo)
- Conteudo do programa (se inscrito)

Notificacoes Push:
- Horario das refeicoes
- Lembrete de agua
- Lembrete de pesagem
- Nova mensagem
- Consulta proxima
```

## 2.12 Modulo: Inteligencia e Relatorios

```
Dashboard Nutri:
- Pacientes ativos
- Consultas do mes
- Faturamento
- Taxa de retorno
- NPS/Satisfacao

Metricas de Pacientes:
- Aderencia ao plano
- Evolucao media
- Tempo medio para resultado
- Pacientes em risco (nao engajando)

Relatorios:
- Evolucao do paciente (PDF)
- Comparativo de exames
- Grafico de peso
- Antes/Depois
```

---

# PARTE 3: SCHEMA DO BANCO DE DADOS (PRISMA)

```prisma
// ============================================
// ENUMS
// ============================================

enum Gender {
  MALE
  FEMALE
  OTHER
}

enum GoalType {
  WEIGHT_LOSS       // Emagrecimento
  MUSCLE_GAIN       // Ganho de massa
  HEALTH            // Saude geral
  SPORTS            // Performance esportiva
  CLINICAL          // Tratamento clinico
  MAINTENANCE       // Manutencao
  PREGNANCY         // Gestacao
  POSTPARTUM        // Pos-parto
}

enum ActivityLevel {
  SEDENTARY         // Sedentario
  LIGHTLY_ACTIVE    // Levemente ativo
  MODERATELY_ACTIVE // Moderadamente ativo
  VERY_ACTIVE       // Muito ativo
  EXTREMELY_ACTIVE  // Extremamente ativo
}

enum MealType {
  BREAKFAST         // Cafe da manha
  MORNING_SNACK     // Lanche da manha
  LUNCH             // Almoco
  AFTERNOON_SNACK   // Lanche da tarde
  DINNER            // Jantar
  SUPPER            // Ceia
  PRE_WORKOUT       // Pre-treino
  POST_WORKOUT      // Pos-treino
}

enum AppointmentType {
  FIRST_VISIT       // Primeira consulta
  FOLLOW_UP         // Retorno
  QUICK_CHECK       // Avaliacao rapida
  TELECONSULT       // Teleconsulta
  GROUP             // Consulta em grupo
  EMERGENCY         // Emergencia
}

enum AppointmentStatus {
  SCHEDULED
  CONFIRMED
  IN_PROGRESS
  COMPLETED
  CANCELLED
  NO_SHOW
}

enum SubscriptionStatus {
  ACTIVE
  PAUSED
  CANCELLED
  EXPIRED
  TRIAL
}

enum PaymentStatus {
  PENDING
  PAID
  FAILED
  REFUNDED
  CANCELLED
}

enum ContentType {
  VIDEO
  PDF
  ARTICLE
  AUDIO
  QUIZ
  TASK
}

enum DietType {
  STANDARD
  LOW_CARB
  KETOGENIC
  MEDITERRANEAN
  VEGETARIAN
  VEGAN
  PALEO
  GLUTEN_FREE
  LACTOSE_FREE
  DIABETIC
  RENAL
  POST_BARIATRIC
}

// ============================================
// CORE: CLINICA/PROFISSIONAL
// ============================================

model Clinic {
  id              String   @id @default(cuid())
  name            String
  slug            String   @unique
  cnpj            String?  @unique
  phone           String
  email           String?

  // Endereco
  address         String?
  city            String?
  state           String?
  zipCode         String?

  // Branding
  logoUrl         String?
  primaryColor    String?
  secondaryColor  String?

  // WhatsApp
  whatsappInstanceId  String?
  whatsappConnected   Boolean @default(false)

  // Configuracoes
  settings        Json     @default("{}")

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  professionals   Professional[]
  patients        Patient[]
  appointments    Appointment[]
  mealPlans       MealPlan[]
  recipes         Recipe[]
  programs        Program[]
  subscriptionPlans SubscriptionPlan[]
  foods           Food[]
  templates       PlanTemplate[]
  campaigns       Campaign[]

  @@map("clinics")
}

model Professional {
  id              String   @id @default(cuid())
  clinicId        String
  name            String
  email           String
  phone           String
  role            String   // NUTRITIONIST, ADMIN, SECRETARY

  // Profissional
  crn             String?  // Registro no conselho
  specialties     String[] // Esportiva, Clinica, Estetica
  bio             String?
  photoUrl        String?

  // Auth
  passwordHash    String?
  otpCode         String?
  otpExpiresAt    DateTime?
  isActive        Boolean  @default(true)

  // Agenda
  workingHours    Json?    // Horarios de atendimento
  appointmentDuration Int  @default(60) // Duracao padrao

  // Financeiro
  consultationFee Decimal? @db.Decimal(10,2)
  returnFee       Decimal? @db.Decimal(10,2)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  clinic          Clinic   @relation(fields: [clinicId], references: [id])
  patients        Patient[]
  appointments    Appointment[]
  mealPlans       MealPlan[]
  assessments     Assessment[]
  recipes         Recipe[]
  programs        Program[]
  groupSessions   GroupSession[]

  @@unique([clinicId, email])
  @@unique([clinicId, crn])
  @@map("professionals")
}

// ============================================
// PACIENTES
// ============================================

model Patient {
  id              String   @id @default(cuid())
  clinicId        String
  professionalId  String?  // Nutri responsavel

  // Dados pessoais
  name            String
  email           String?
  phone           String
  cpf             String?
  birthDate       DateTime?
  gender          Gender?

  // Endereco
  address         String?
  city            String?
  state           String?
  zipCode         String?

  // Profissional
  occupation      String?
  workSchedule    String?  // Horario de trabalho
  lunchBreak      String?  // Horario de almoco

  // Objetivo
  goalType        GoalType?
  targetWeight    Decimal? @db.Decimal(5,2)
  targetDate      DateTime?
  motivation      String?

  // Dados de saude
  pathologies     String[] // Diabetes, hipertensao, etc
  allergies       String[] // Alergias alimentares
  intolerances    String[] // Lactose, gluten
  medications     String[]
  supplements     String[]
  surgeries       String[] // Cirurgias previas
  familyHistory   String?

  // Habitos
  smoker          Boolean  @default(false)
  alcoholFrequency String? // Nunca, social, frequente
  sleepQuality    String?  // Bom, regular, ruim
  sleepHours      Decimal? @db.Decimal(3,1)
  stressLevel     String?  // Baixo, medio, alto
  waterIntake     Decimal? @db.Decimal(4,2) // Litros/dia
  activityLevel   ActivityLevel?
  exerciseTypes   String[]
  exerciseFrequency String?

  // Preferencias alimentares
  likedFoods      String[]
  dislikedFoods   String[]
  dietaryRestrictions String[] // Vegano, kosher, halal
  mealsPerDay     Int?
  eatsOut         String?  // Frequencia
  whosCooking     String?  // Quem cozinha
  foodBudget      Decimal? @db.Decimal(10,2)

  // Status
  isActive        Boolean  @default(true)
  status          String   @default("ACTIVE") // ACTIVE, INACTIVE, DISCHARGED

  // App
  appUserId       String?  // ID no app
  lastAppAccess   DateTime?
  pushToken       String?

  // Financeiro
  totalSpent      Decimal  @default(0) @db.Decimal(10,2)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  lastVisitAt     DateTime?

  // Relations
  clinic          Clinic   @relation(fields: [clinicId], references: [id])
  professional    Professional? @relation(fields: [professionalId], references: [id])
  assessments     Assessment[]
  appointments    Appointment[]
  mealPlans       MealPlan[]
  foodDiary       FoodDiaryEntry[]
  weightRecords   WeightRecord[]
  measurementRecords MeasurementRecord[]
  waterRecords    WaterRecord[]
  labResults      LabResult[]
  subscriptions   Subscription[]
  programEnrollments ProgramEnrollment[]
  payments        Payment[]
  messages        Message[]
  progressPhotos  ProgressPhoto[]

  @@unique([clinicId, cpf])
  @@index([clinicId, phone])
  @@index([professionalId])
  @@map("patients")
}

// ============================================
// AVALIACAO NUTRICIONAL
// ============================================

model Assessment {
  id              String   @id @default(cuid())
  patientId       String
  professionalId  String
  appointmentId   String?

  assessmentDate  DateTime @default(now())
  assessmentType  String   // INITIAL, FOLLOW_UP

  // Antropometria
  weight          Decimal? @db.Decimal(5,2) // kg
  height          Decimal? @db.Decimal(4,2) // metros
  bmi             Decimal? @db.Decimal(4,2) // IMC calculado

  // Circunferencias (cm)
  waistCirc       Decimal? @db.Decimal(5,2)
  hipCirc         Decimal? @db.Decimal(5,2)
  waistHipRatio   Decimal? @db.Decimal(4,2)
  armCirc         Decimal? @db.Decimal(5,2)
  thighCirc       Decimal? @db.Decimal(5,2)
  calfCirc        Decimal? @db.Decimal(5,2)
  chestCirc       Decimal? @db.Decimal(5,2)
  neckCirc        Decimal? @db.Decimal(5,2)

  // Dobras cutaneas (mm)
  tricepsFold     Decimal? @db.Decimal(4,1)
  bicepsFold      Decimal? @db.Decimal(4,1)
  subscapularFold Decimal? @db.Decimal(4,1)
  suprailiacFold  Decimal? @db.Decimal(4,1)
  abdominalFold   Decimal? @db.Decimal(4,1)
  thighFold       Decimal? @db.Decimal(4,1)
  calfFold        Decimal? @db.Decimal(4,1)

  // Composicao corporal
  bodyFatPercent  Decimal? @db.Decimal(4,1) // % gordura
  fatMass         Decimal? @db.Decimal(5,2) // kg gordura
  leanMass        Decimal? @db.Decimal(5,2) // kg massa magra
  muscleMass      Decimal? @db.Decimal(5,2) // kg musculo
  boneMass        Decimal? @db.Decimal(4,2) // kg osso
  waterPercent    Decimal? @db.Decimal(4,1) // % agua
  visceralFat     Int?     // Nivel gordura visceral
  metabolicAge    Int?     // Idade metabolica
  bmr             Int?     // Taxa metabolica basal (kcal)

  // Bioimpedancia
  bioimpedanceDevice String? // Marca/modelo
  bioimpedanceRaw Json?    // Dados brutos

  // Recordatorio 24h
  recall24h       Json?    // Estruturado

  // Frequencia alimentar
  foodFrequency   Json?

  // Sinais e sintomas
  signsSymptoms   String[]
  intestinalHabit String?  // Regular, constipacao, diarreia
  intestinalFreq  String?

  // Calculos
  get             Int?     // Gasto energetico total
  proteinNeed     Decimal? @db.Decimal(5,1) // g/dia
  carbNeed        Decimal? @db.Decimal(5,1)
  fatNeed         Decimal? @db.Decimal(5,1)

  // Observacoes
  clinicalNotes   String?
  recommendations String?

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  patient         Patient  @relation(fields: [patientId], references: [id])
  professional    Professional @relation(fields: [professionalId], references: [id])
  appointment     Appointment? @relation(fields: [appointmentId], references: [id])

  @@index([patientId])
  @@index([professionalId])
  @@map("assessments")
}

model LabResult {
  id              String   @id @default(cuid())
  patientId       String

  // Exame
  examDate        DateTime
  labName         String?
  examType        String   // Hemograma, perfil lipidico, etc

  // Resultados
  results         Json     // Estruturado {name, value, unit, reference, status}

  // Arquivo
  fileUrl         String?
  fileName        String?

  // Interpretacao
  interpretation  String?
  alerts          String[] // Valores alterados

  // Timestamps
  createdAt       DateTime @default(now())

  // Relations
  patient         Patient  @relation(fields: [patientId], references: [id])

  @@index([patientId])
  @@map("lab_results")
}

// ============================================
// PLANO ALIMENTAR
// ============================================

model MealPlan {
  id              String   @id @default(cuid())
  clinicId        String
  patientId       String?  // Null para templates
  professionalId  String
  templateId      String?  // Se baseado em template

  // Identificacao
  name            String
  description     String?
  dietType        DietType @default(STANDARD)

  // Metas
  targetCalories  Int?
  targetProtein   Decimal? @db.Decimal(5,1)  // gramas
  targetCarbs     Decimal? @db.Decimal(5,1)
  targetFat       Decimal? @db.Decimal(5,1)
  targetFiber     Decimal? @db.Decimal(5,1)

  // Datas
  startDate       DateTime?
  endDate         DateTime?

  // Status
  isActive        Boolean  @default(true)
  isTemplate      Boolean  @default(false)

  // PDF gerado
  pdfUrl          String?
  generatedAt     DateTime?

  // Observacoes
  notes           String?
  instructions    String?

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  clinic          Clinic   @relation(fields: [clinicId], references: [id])
  patient         Patient? @relation(fields: [patientId], references: [id])
  professional    Professional @relation(fields: [professionalId], references: [id])
  template        PlanTemplate? @relation(fields: [templateId], references: [id])
  meals           Meal[]
  shoppingLists   ShoppingList[]

  @@index([clinicId])
  @@index([patientId])
  @@map("meal_plans")
}

model PlanTemplate {
  id              String   @id @default(cuid())
  clinicId        String

  name            String
  description     String?
  dietType        DietType
  targetCalories  Int?
  forGoalType     GoalType?

  isPublic        Boolean  @default(false)

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  clinic          Clinic   @relation(fields: [clinicId], references: [id])
  mealPlans       MealPlan[]

  @@map("plan_templates")
}

model Meal {
  id              String   @id @default(cuid())
  mealPlanId      String

  // Refeicao
  mealType        MealType
  name            String?  // Nome customizado
  time            String?  // HH:MM sugerido
  dayOfWeek       Int?     // 0-6, null = todos os dias

  // Metas da refeicao
  targetCalories  Int?
  targetProtein   Decimal? @db.Decimal(5,1)
  targetCarbs     Decimal? @db.Decimal(5,1)
  targetFat       Decimal? @db.Decimal(5,1)

  // Ordem
  sortOrder       Int      @default(0)

  // Observacoes
  notes           String?

  // Relations
  mealPlan        MealPlan @relation(fields: [mealPlanId], references: [id])
  options         MealOption[]

  @@index([mealPlanId])
  @@map("meals")
}

model MealOption {
  id              String   @id @default(cuid())
  mealId          String

  // Opcao
  name            String?  // "Opcao 1", "Dia de treino"
  isDefault       Boolean  @default(false)

  // Totais calculados
  totalCalories   Int?
  totalProtein    Decimal? @db.Decimal(5,1)
  totalCarbs      Decimal? @db.Decimal(5,1)
  totalFat        Decimal? @db.Decimal(5,1)
  totalFiber      Decimal? @db.Decimal(5,1)

  // Ordem
  sortOrder       Int      @default(0)

  // Relations
  meal            Meal     @relation(fields: [mealId], references: [id])
  items           MealItem[]

  @@index([mealId])
  @@map("meal_options")
}

model MealItem {
  id              String   @id @default(cuid())
  mealOptionId    String
  foodId          String?
  recipeId        String?

  // Quantidade
  quantity        Decimal  @db.Decimal(6,2)
  unit            String   // g, ml, unidade, colher, xicara
  householdMeasure String? // "1 colher de sopa"

  // Nutricao calculada
  calories        Int?
  protein         Decimal? @db.Decimal(5,1)
  carbs           Decimal? @db.Decimal(5,1)
  fat             Decimal? @db.Decimal(5,1)
  fiber           Decimal? @db.Decimal(5,1)

  // Substituicoes
  substitutions   String[] // IDs de alimentos alternativos

  // Observacao
  notes           String?

  // Ordem
  sortOrder       Int      @default(0)

  // Relations
  mealOption      MealOption @relation(fields: [mealOptionId], references: [id])
  food            Food?      @relation(fields: [foodId], references: [id])
  recipe          Recipe?    @relation(fields: [recipeId], references: [id])

  @@index([mealOptionId])
  @@map("meal_items")
}

model Food {
  id              String   @id @default(cuid())
  clinicId        String?  // Null para base publica

  // Identificacao
  name            String
  brand           String?
  barcode         String?
  category        String   // Frutas, carnes, laticinios, etc

  // Porcao padrao
  servingSize     Decimal  @db.Decimal(6,2)
  servingUnit     String   // g, ml

  // Nutricao por porcao
  calories        Int
  protein         Decimal  @db.Decimal(5,1)
  carbs           Decimal  @db.Decimal(5,1)
  fat             Decimal  @db.Decimal(5,1)
  fiber           Decimal? @db.Decimal(5,1)
  sodium          Decimal? @db.Decimal(7,1) // mg
  sugar           Decimal? @db.Decimal(5,1)
  saturatedFat    Decimal? @db.Decimal(5,1)
  transFat        Decimal? @db.Decimal(5,2)
  cholesterol     Decimal? @db.Decimal(6,1) // mg

  // Micronutrientes (opcional)
  vitaminA        Decimal? @db.Decimal(7,1)
  vitaminC        Decimal? @db.Decimal(7,1)
  vitaminD        Decimal? @db.Decimal(7,2)
  calcium         Decimal? @db.Decimal(7,1)
  iron            Decimal? @db.Decimal(5,2)
  potassium       Decimal? @db.Decimal(7,1)

  // Medidas caseiras
  householdMeasures Json?  // [{name: "1 colher sopa", grams: 15}, ...]

  // Tags
  isOrganic       Boolean  @default(false)
  isGlutenFree    Boolean  @default(false)
  isLactoseFree   Boolean  @default(false)
  isVegan         Boolean  @default(false)
  isVegetarian    Boolean  @default(false)

  // Fonte
  source          String?  // TACO, IBGE, USDA, manual

  // Status
  isActive        Boolean  @default(true)
  isVerified      Boolean  @default(false)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  clinic          Clinic?  @relation(fields: [clinicId], references: [id])
  mealItems       MealItem[]
  diaryEntryFoods DiaryEntryFood[]

  @@index([clinicId])
  @@index([name])
  @@index([category])
  @@map("foods")
}

// ============================================
// RECEITAS
// ============================================

model Recipe {
  id              String   @id @default(cuid())
  clinicId        String
  professionalId  String

  // Identificacao
  name            String
  description     String?
  category        String   // Cafe, almoco, lanche, sobremesa
  cuisine         String?  // Brasileira, italiana, etc

  // Tempo e dificuldade
  prepTime        Int?     // Minutos
  cookTime        Int?
  totalTime       Int?
  difficulty      String?  // EASY, MEDIUM, HARD
  servings        Int      @default(1)

  // Modo de preparo
  instructions    String   // Texto ou JSON estruturado
  tips            String?

  // Media
  imageUrl        String?
  videoUrl        String?
  images          String[]

  // Nutricao por porcao (calculada)
  caloriesPerServing Int?
  proteinPerServing Decimal? @db.Decimal(5,1)
  carbsPerServing  Decimal? @db.Decimal(5,1)
  fatPerServing    Decimal? @db.Decimal(5,1)
  fiberPerServing  Decimal? @db.Decimal(5,1)

  // Custo
  estimatedCost   Decimal? @db.Decimal(10,2)

  // Tags
  tags            String[] // Low carb, rapida, economica
  isGlutenFree    Boolean  @default(false)
  isLactoseFree   Boolean  @default(false)
  isVegan         Boolean  @default(false)
  isVegetarian    Boolean  @default(false)

  // Visibilidade
  isPublic        Boolean  @default(false) // Todos pacientes
  isPublished     Boolean  @default(true)

  // Stats
  viewCount       Int      @default(0)
  favoriteCount   Int      @default(0)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  clinic          Clinic   @relation(fields: [clinicId], references: [id])
  professional    Professional @relation(fields: [professionalId], references: [id])
  ingredients     RecipeIngredient[]
  mealItems       MealItem[]

  @@index([clinicId])
  @@index([category])
  @@map("recipes")
}

model RecipeIngredient {
  id              String   @id @default(cuid())
  recipeId        String
  foodId          String?

  // Ingrediente
  name            String   // Nome como aparece na receita
  quantity        Decimal  @db.Decimal(6,2)
  unit            String
  preparation     String?  // "picado", "em cubos"

  // Opcional
  isOptional      Boolean  @default(false)
  substitutes     String?  // Sugestoes de substituicao

  // Ordem
  sortOrder       Int      @default(0)

  // Relations
  recipe          Recipe   @relation(fields: [recipeId], references: [id])

  @@index([recipeId])
  @@map("recipe_ingredients")
}

// ============================================
// LISTA DE COMPRAS
// ============================================

model ShoppingList {
  id              String   @id @default(cuid())
  mealPlanId      String
  patientId       String?

  // Periodo
  weekStart       DateTime?
  weekEnd         DateTime?

  // Status
  isCompleted     Boolean  @default(false)

  // PDF
  pdfUrl          String?

  // Timestamps
  createdAt       DateTime @default(now())

  // Relations
  mealPlan        MealPlan @relation(fields: [mealPlanId], references: [id])
  items           ShoppingItem[]

  @@map("shopping_lists")
}

model ShoppingItem {
  id              String   @id @default(cuid())
  shoppingListId  String

  // Item
  name            String
  quantity        Decimal  @db.Decimal(6,2)
  unit            String
  category        String   // Hortifruti, carnes, etc

  // Status
  isChecked       Boolean  @default(false)

  // Preco estimado
  estimatedPrice  Decimal? @db.Decimal(10,2)

  // Relations
  shoppingList    ShoppingList @relation(fields: [shoppingListId], references: [id])

  @@map("shopping_items")
}

// ============================================
// DIARIO E ACOMPANHAMENTO
// ============================================

model FoodDiaryEntry {
  id              String   @id @default(cuid())
  patientId       String

  // Data/Hora
  date            DateTime @db.Date
  time            String?  // HH:MM
  mealType        MealType

  // Local e contexto
  location        String?  // Casa, restaurante, trabalho
  mood            String?  // Feliz, ansioso, triste
  hungerLevel     Int?     // 1-10
  satisfactionLevel Int?   // 1-10

  // Foto
  photoUrl        String?

  // Aderencia
  followedPlan    Boolean? // Seguiu o plano?
  notes           String?

  // Totais calculados
  totalCalories   Int?
  totalProtein    Decimal? @db.Decimal(5,1)
  totalCarbs      Decimal? @db.Decimal(5,1)
  totalFat        Decimal? @db.Decimal(5,1)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  patient         Patient  @relation(fields: [patientId], references: [id])
  foods           DiaryEntryFood[]

  @@index([patientId, date])
  @@map("food_diary_entries")
}

model DiaryEntryFood {
  id              String   @id @default(cuid())
  diaryEntryId    String
  foodId          String?

  // Alimento
  name            String
  quantity        Decimal  @db.Decimal(6,2)
  unit            String

  // Nutricao
  calories        Int?
  protein         Decimal? @db.Decimal(5,1)
  carbs           Decimal? @db.Decimal(5,1)
  fat             Decimal? @db.Decimal(5,1)

  // Relations
  diaryEntry      FoodDiaryEntry @relation(fields: [diaryEntryId], references: [id])
  food            Food?          @relation(fields: [foodId], references: [id])

  @@map("diary_entry_foods")
}

model WeightRecord {
  id              String   @id @default(cuid())
  patientId       String

  date            DateTime @db.Date
  weight          Decimal  @db.Decimal(5,2)
  source          String   @default("MANUAL") // MANUAL, APP, SCALE_SYNC
  notes           String?

  createdAt       DateTime @default(now())

  // Relations
  patient         Patient  @relation(fields: [patientId], references: [id])

  @@index([patientId, date])
  @@map("weight_records")
}

model MeasurementRecord {
  id              String   @id @default(cuid())
  patientId       String

  date            DateTime @db.Date

  // Medidas (cm)
  waist           Decimal? @db.Decimal(5,2)
  hip             Decimal? @db.Decimal(5,2)
  arm             Decimal? @db.Decimal(5,2)
  thigh           Decimal? @db.Decimal(5,2)
  calf            Decimal? @db.Decimal(5,2)
  chest           Decimal? @db.Decimal(5,2)

  notes           String?
  createdAt       DateTime @default(now())

  // Relations
  patient         Patient  @relation(fields: [patientId], references: [id])

  @@index([patientId, date])
  @@map("measurement_records")
}

model WaterRecord {
  id              String   @id @default(cuid())
  patientId       String

  date            DateTime @db.Date
  amount          Int      // ml
  time            String?  // HH:MM

  createdAt       DateTime @default(now())

  // Relations
  patient         Patient  @relation(fields: [patientId], references: [id])

  @@index([patientId, date])
  @@map("water_records")
}

model ProgressPhoto {
  id              String   @id @default(cuid())
  patientId       String

  date            DateTime @db.Date
  photoUrl        String
  angle           String?  // FRONT, SIDE, BACK
  notes           String?

  createdAt       DateTime @default(now())

  // Relations
  patient         Patient  @relation(fields: [patientId], references: [id])

  @@index([patientId, date])
  @@map("progress_photos")
}

// ============================================
// AGENDA E CONSULTAS
// ============================================

model Appointment {
  id              String   @id @default(cuid())
  clinicId        String
  patientId       String
  professionalId  String

  // Tipo e data
  appointmentType AppointmentType
  scheduledDate   DateTime
  scheduledTime   String   // HH:MM
  duration        Int      // Minutos
  endTime         String?

  // Status
  status          AppointmentStatus @default(SCHEDULED)
  confirmedAt     DateTime?
  startedAt       DateTime?
  completedAt     DateTime?
  cancelledAt     DateTime?
  cancellationReason String?

  // Teleconsulta
  isOnline        Boolean  @default(false)
  meetingUrl      String?
  meetingId       String?

  // Valores
  price           Decimal? @db.Decimal(10,2)
  isPaid          Boolean  @default(false)

  // Lembretes
  reminder24hSent Boolean  @default(false)
  reminder2hSent  Boolean  @default(false)

  // Notas
  notes           String?
  internalNotes   String?

  // Prontuario
  soapNote        Json?    // Subjetivo, Objetivo, Avaliacao, Plano

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  clinic          Clinic   @relation(fields: [clinicId], references: [id])
  patient         Patient  @relation(fields: [patientId], references: [id])
  professional    Professional @relation(fields: [professionalId], references: [id])
  assessments     Assessment[]

  @@index([clinicId, scheduledDate])
  @@index([professionalId, scheduledDate])
  @@index([patientId])
  @@map("appointments")
}

// ============================================
// PROGRAMAS E GRUPOS
// ============================================

model Program {
  id              String   @id @default(cuid())
  clinicId        String
  professionalId  String

  // Programa
  name            String
  slug            String
  description     String?
  shortDescription String?
  imageUrl        String?
  videoUrl        String?  // Video de apresentacao

  // Tipo
  programType     String   // COURSE, CHALLENGE, GROUP, MENTORSHIP
  goalType        GoalType?
  duration        Int?     // Dias
  maxParticipants Int?

  // Datas
  startDate       DateTime?
  endDate         DateTime?
  enrollmentDeadline DateTime?

  // Preco
  price           Decimal  @db.Decimal(10,2)
  originalPrice   Decimal? @db.Decimal(10,2)
  installments    Int      @default(1)

  // Conteudo
  totalModules    Int      @default(0)
  totalLessons    Int      @default(0)

  // Status
  isPublished     Boolean  @default(false)
  isActive        Boolean  @default(true)

  // Stats
  enrollmentCount Int      @default(0)
  completionRate  Decimal? @db.Decimal(5,2)
  averageRating   Decimal? @db.Decimal(3,2)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  clinic          Clinic   @relation(fields: [clinicId], references: [id])
  professional    Professional @relation(fields: [professionalId], references: [id])
  modules         ProgramModule[]
  enrollments     ProgramEnrollment[]
  groupSessions   GroupSession[]

  @@unique([clinicId, slug])
  @@index([clinicId])
  @@map("programs")
}

model ProgramModule {
  id              String   @id @default(cuid())
  programId       String

  title           String
  description     String?
  sortOrder       Int      @default(0)

  // Liberacao
  releaseDay      Int?     // Dia de liberacao (1, 7, 14...)
  releaseDate     DateTime?

  // Relations
  program         Program  @relation(fields: [programId], references: [id])
  lessons         ProgramLesson[]

  @@index([programId])
  @@map("program_modules")
}

model ProgramLesson {
  id              String   @id @default(cuid())
  moduleId        String

  title           String
  description     String?
  contentType     ContentType
  contentUrl      String?  // URL do video/PDF
  content         String?  // Texto/HTML
  duration        Int?     // Minutos

  // Materiais
  attachments     String[] // URLs de arquivos

  // Ordem
  sortOrder       Int      @default(0)

  // Relations
  module          ProgramModule @relation(fields: [moduleId], references: [id])
  progress        LessonProgress[]

  @@index([moduleId])
  @@map("program_lessons")
}

model ProgramEnrollment {
  id              String   @id @default(cuid())
  programId       String
  patientId       String

  // Status
  status          String   @default("ACTIVE") // ACTIVE, COMPLETED, CANCELLED, EXPIRED
  enrolledAt      DateTime @default(now())
  completedAt     DateTime?
  expiresAt       DateTime?

  // Progresso
  progress        Decimal  @default(0) @db.Decimal(5,2) // 0-100%
  lessonsCompleted Int     @default(0)

  // Pagamento
  amountPaid      Decimal  @db.Decimal(10,2)
  paymentStatus   PaymentStatus @default(PENDING)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  program         Program  @relation(fields: [programId], references: [id])
  patient         Patient  @relation(fields: [patientId], references: [id])
  lessonProgress  LessonProgress[]

  @@unique([programId, patientId])
  @@index([patientId])
  @@map("program_enrollments")
}

model LessonProgress {
  id              String   @id @default(cuid())
  enrollmentId    String
  lessonId        String

  isCompleted     Boolean  @default(false)
  completedAt     DateTime?
  watchTime       Int?     // Segundos assistidos
  lastPosition    Int?     // Posicao no video

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  enrollment      ProgramEnrollment @relation(fields: [enrollmentId], references: [id])
  lesson          ProgramLesson     @relation(fields: [lessonId], references: [id])

  @@unique([enrollmentId, lessonId])
  @@map("lesson_progress")
}

model GroupSession {
  id              String   @id @default(cuid())
  programId       String
  professionalId  String

  // Sessao
  title           String
  description     String?
  sessionType     String   // LIVE, Q_AND_A, WORKSHOP

  // Data
  scheduledDate   DateTime
  scheduledTime   String
  duration        Int      // Minutos

  // Link
  meetingUrl      String?
  recordingUrl    String?

  // Status
  status          String   @default("SCHEDULED") // SCHEDULED, LIVE, COMPLETED, CANCELLED

  // Timestamps
  createdAt       DateTime @default(now())

  // Relations
  program         Program  @relation(fields: [programId], references: [id])
  professional    Professional @relation(fields: [professionalId], references: [id])

  @@index([programId])
  @@map("group_sessions")
}

// ============================================
// ASSINATURAS
// ============================================

model SubscriptionPlan {
  id              String   @id @default(cuid())
  clinicId        String

  // Plano
  name            String
  description     String?
  features        String[] // Lista de beneficios

  // Preco
  monthlyPrice    Decimal  @db.Decimal(10,2)
  quarterlyPrice  Decimal? @db.Decimal(10,2)
  yearlyPrice     Decimal? @db.Decimal(10,2)

  // Beneficios
  consultationsPerMonth Int @default(0)
  hasAppAccess    Boolean  @default(true)
  hasRecipes      Boolean  @default(true)
  hasMealPlans    Boolean  @default(true)
  hasCommunity    Boolean  @default(false)
  hasLives        Boolean  @default(false)
  hasDirectSupport Boolean @default(false)

  // Status
  isActive        Boolean  @default(true)
  isPopular       Boolean  @default(false)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  clinic          Clinic   @relation(fields: [clinicId], references: [id])
  subscriptions   Subscription[]

  @@map("subscription_plans")
}

model Subscription {
  id              String   @id @default(cuid())
  planId          String
  patientId       String

  // Status
  status          SubscriptionStatus @default(ACTIVE)
  billingPeriod   String   // MONTHLY, QUARTERLY, YEARLY

  // Datas
  startDate       DateTime
  currentPeriodStart DateTime
  currentPeriodEnd DateTime
  cancelledAt     DateTime?
  cancelReason    String?

  // Pagamento
  amount          Decimal  @db.Decimal(10,2)
  paymentMethod   String?
  externalId      String?  // ID no gateway

  // Uso
  consultationsUsed Int    @default(0)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  plan            SubscriptionPlan @relation(fields: [planId], references: [id])
  patient         Patient          @relation(fields: [patientId], references: [id])
  payments        Payment[]

  @@index([patientId])
  @@index([status])
  @@map("subscriptions")
}

// ============================================
// FINANCEIRO
// ============================================

model Payment {
  id              String   @id @default(cuid())
  clinicId        String
  patientId       String
  subscriptionId  String?
  appointmentId   String?
  programEnrollmentId String?

  // Valor
  amount          Decimal  @db.Decimal(10,2)
  discount        Decimal  @default(0) @db.Decimal(10,2)
  finalAmount     Decimal  @db.Decimal(10,2)

  // Pagamento
  paymentMethod   String   // PIX, CREDIT_CARD, BOLETO, CASH
  status          PaymentStatus @default(PENDING)
  paidAt          DateTime?

  // Gateway
  externalId      String?
  externalStatus  String?
  receiptUrl      String?

  // Parcelamento
  installments    Int      @default(1)
  installmentNumber Int?

  // Tipo
  paymentType     String   // CONSULTATION, SUBSCRIPTION, PROGRAM, PACKAGE

  // Nota fiscal
  invoiceNumber   String?
  invoiceUrl      String?

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  patient         Patient  @relation(fields: [patientId], references: [id])
  subscription    Subscription? @relation(fields: [subscriptionId], references: [id])

  @@index([clinicId, createdAt])
  @@index([patientId])
  @@map("payments")
}

// ============================================
// COMUNICACAO
// ============================================

model Message {
  id              String   @id @default(cuid())
  clinicId        String
  patientId       String

  // Mensagem
  direction       String   // INBOUND, OUTBOUND
  channel         String   // WHATSAPP, EMAIL, APP, SMS
  content         String
  mediaUrl        String?

  // Status
  status          String   @default("SENT")
  sentAt          DateTime?
  deliveredAt     DateTime?
  readAt          DateTime?

  // Contexto
  messageType     String?  // REMINDER, MEAL_PLAN, MOTIVATION, SUPPORT

  // Timestamps
  createdAt       DateTime @default(now())

  // Relations
  patient         Patient  @relation(fields: [patientId], references: [id])

  @@index([clinicId])
  @@index([patientId])
  @@map("messages")
}

model Campaign {
  id              String   @id @default(cuid())
  clinicId        String

  name            String
  type            String   // REACTIVATION, BIRTHDAY, WEIGHT_CHECK, PROMOTION
  channel         String   // WHATSAPP, EMAIL
  message         String

  // Segmento
  segmentType     String?
  customFilter    Json?

  // Status
  status          String   @default("DRAFT")
  scheduledFor    DateTime?
  completedAt     DateTime?

  // Stats
  totalRecipients Int      @default(0)
  sentCount       Int      @default(0)
  openCount       Int      @default(0)
  responseCount   Int      @default(0)

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  clinic          Clinic   @relation(fields: [clinicId], references: [id])

  @@map("campaigns")
}

model MessageTemplate {
  id              String   @id @default(cuid())
  clinicId        String

  name            String
  type            String   // APPOINTMENT_REMINDER, MEAL_PLAN_SENT, MOTIVATION, WEIGHT_CHECK
  channel         String   // WHATSAPP, EMAIL, SMS
  subject         String?  // Para email
  content         String
  variables       String[]

  isActive        Boolean  @default(true)

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([clinicId, type, channel])
  @@map("message_templates")
}
```

---

# PARTE 4: ENDPOINTS DA API

## 4.1 Autenticacao
```
POST   /api/auth/login              # Login
POST   /api/auth/register           # Registro clinica
POST   /api/auth/otp/request        # Solicitar OTP
POST   /api/auth/otp/verify         # Verificar OTP
GET    /api/auth/me                 # Usuario atual
POST   /api/auth/logout             # Logout
```

## 4.2 Pacientes
```
GET    /api/patients                # Listar pacientes
GET    /api/patients/:id            # Detalhes
POST   /api/patients                # Criar
PUT    /api/patients/:id            # Atualizar
DELETE /api/patients/:id            # Remover
GET    /api/patients/:id/timeline   # Timeline completa
GET    /api/patients/:id/evolution  # Evolucao (graficos)
POST   /api/patients/:id/discharge  # Alta nutricional
```

## 4.3 Avaliacoes
```
GET    /api/assessments             # Listar avaliacoes
GET    /api/assessments/:id         # Detalhes
POST   /api/assessments             # Criar avaliacao
PUT    /api/assessments/:id         # Atualizar
GET    /api/assessments/:id/pdf     # Exportar PDF
POST   /api/assessments/calculate   # Calcular GET/TMB/Macros
```

## 4.4 Exames Laboratoriais
```
GET    /api/lab-results             # Listar exames
POST   /api/lab-results             # Cadastrar exame
GET    /api/lab-results/:id         # Detalhes
PUT    /api/lab-results/:id         # Atualizar
GET    /api/lab-results/compare     # Comparativo entre datas
```

## 4.5 Planos Alimentares
```
GET    /api/meal-plans              # Listar planos
GET    /api/meal-plans/:id          # Detalhes
POST   /api/meal-plans              # Criar plano
PUT    /api/meal-plans/:id          # Atualizar
DELETE /api/meal-plans/:id          # Remover
POST   /api/meal-plans/:id/clone    # Clonar plano
GET    /api/meal-plans/:id/pdf      # Gerar PDF
POST   /api/meal-plans/:id/send     # Enviar ao paciente

GET    /api/meal-plans/:id/meals    # Refeicoes do plano
POST   /api/meal-plans/:id/meals    # Adicionar refeicao
PUT    /api/meals/:id               # Atualizar refeicao
DELETE /api/meals/:id               # Remover refeicao

POST   /api/meals/:id/options       # Adicionar opcao
PUT    /api/meal-options/:id        # Atualizar opcao
POST   /api/meal-options/:id/items  # Adicionar item
```

## 4.6 Alimentos
```
GET    /api/foods                   # Buscar alimentos
GET    /api/foods/:id               # Detalhes
POST   /api/foods                   # Criar alimento customizado
PUT    /api/foods/:id               # Atualizar
GET    /api/foods/categories        # Categorias
GET    /api/foods/search            # Busca avancada
```

## 4.7 Receitas
```
GET    /api/recipes                 # Listar receitas
GET    /api/recipes/:id             # Detalhes
POST   /api/recipes                 # Criar
PUT    /api/recipes/:id             # Atualizar
DELETE /api/recipes/:id             # Remover
POST   /api/recipes/:id/calculate   # Calcular nutricao
GET    /api/recipes/categories      # Categorias
GET    /api/recipes/tags            # Tags disponiveis
```

## 4.8 Lista de Compras
```
GET    /api/shopping-lists          # Listar
POST   /api/shopping-lists/generate # Gerar do plano
GET    /api/shopping-lists/:id      # Detalhes
PUT    /api/shopping-lists/:id/items/:itemId # Marcar item
GET    /api/shopping-lists/:id/pdf  # PDF
```

## 4.9 Diario do Paciente (App)
```
GET    /api/diary/entries           # Listar entradas
POST   /api/diary/entries           # Criar entrada
PUT    /api/diary/entries/:id       # Atualizar
DELETE /api/diary/entries/:id       # Remover
POST   /api/diary/entries/:id/photo # Upload foto

GET    /api/diary/weight            # Historico peso
POST   /api/diary/weight            # Registrar peso

GET    /api/diary/measurements      # Historico medidas
POST   /api/diary/measurements      # Registrar medidas

GET    /api/diary/water             # Historico agua
POST   /api/diary/water             # Registrar agua

GET    /api/diary/photos            # Fotos progresso
POST   /api/diary/photos            # Upload foto progresso
```

## 4.10 Agenda
```
GET    /api/appointments            # Listar consultas
GET    /api/appointments/:id        # Detalhes
POST   /api/appointments            # Agendar
PUT    /api/appointments/:id        # Atualizar
POST   /api/appointments/:id/confirm # Confirmar
POST   /api/appointments/:id/start  # Iniciar
POST   /api/appointments/:id/complete # Finalizar
POST   /api/appointments/:id/cancel # Cancelar
GET    /api/appointments/calendar   # Calendario
GET    /api/appointments/available  # Horarios disponiveis
```

## 4.11 Programas e Grupos
```
GET    /api/programs                # Listar programas
GET    /api/programs/:id            # Detalhes
POST   /api/programs                # Criar
PUT    /api/programs/:id            # Atualizar
POST   /api/programs/:id/publish    # Publicar

GET    /api/programs/:id/modules    # Modulos
POST   /api/programs/:id/modules    # Criar modulo
PUT    /api/modules/:id             # Atualizar modulo

POST   /api/modules/:id/lessons     # Criar aula
PUT    /api/lessons/:id             # Atualizar aula

GET    /api/programs/:id/enrollments # Matriculas
POST   /api/programs/:id/enroll     # Matricular
GET    /api/enrollments/:id/progress # Progresso
POST   /api/enrollments/:id/complete-lesson # Marcar aula concluida

GET    /api/programs/:id/sessions   # Sessoes ao vivo
POST   /api/programs/:id/sessions   # Criar sessao
```

## 4.12 Assinaturas
```
GET    /api/subscription-plans      # Planos disponiveis
POST   /api/subscription-plans      # Criar plano
PUT    /api/subscription-plans/:id  # Atualizar

GET    /api/subscriptions           # Assinaturas ativas
POST   /api/subscriptions           # Criar assinatura
PUT    /api/subscriptions/:id       # Atualizar
POST   /api/subscriptions/:id/cancel # Cancelar
POST   /api/subscriptions/:id/pause # Pausar
POST   /api/subscriptions/:id/resume # Retomar
```

## 4.13 Financeiro
```
GET    /api/payments                # Listar pagamentos
POST   /api/payments                # Registrar pagamento
GET    /api/payments/:id            # Detalhes
POST   /api/payments/:id/refund     # Reembolso

GET    /api/finance/dashboard       # Dashboard
GET    /api/finance/reports/revenue # Receita
GET    /api/finance/reports/patients # Por paciente
GET    /api/finance/reports/services # Por servico
```

## 4.14 WhatsApp
```
POST   /api/whatsapp/system/setup   # Configurar
GET    /api/whatsapp/system/status  # Status
GET    /api/whatsapp/system/qrcode  # QR Code
POST   /api/whatsapp/send/text      # Enviar texto
POST   /api/whatsapp/send/meal-plan # Enviar plano
POST   /api/whatsapp/send/reminder  # Enviar lembrete
POST   /api/whatsapp/webhooks       # Receber mensagens
```

## 4.15 Analytics
```
GET    /api/analytics/dashboard     # KPIs
GET    /api/analytics/patients      # Metricas pacientes
GET    /api/analytics/appointments  # Metricas consultas
GET    /api/analytics/retention     # Retencao
GET    /api/analytics/programs      # Metricas programas
```

---

# PARTE 5: PAGINAS DO FRONTEND

```
/                               # Landing page
/login                          # Login
/register                       # Registro

/dashboard                      # Dashboard principal

/pacientes                      # Lista pacientes
/pacientes/novo                 # Cadastrar
/pacientes/:id                  # Perfil completo
/pacientes/:id/avaliacao        # Nova avaliacao
/pacientes/:id/plano            # Criar/editar plano
/pacientes/:id/evolucao         # Graficos evolucao
/pacientes/:id/exames           # Exames laboratoriais

/agenda                         # Calendario
/agenda/nova-consulta           # Agendar
/atendimento/:id                # Tela de atendimento

/planos                         # Biblioteca de planos
/planos/novo                    # Criar plano
/planos/:id                     # Editar plano
/planos/:id/preview             # Preview PDF

/receitas                       # Biblioteca receitas
/receitas/nova                  # Criar receita
/receitas/:id                   # Editar receita

/alimentos                      # Banco de alimentos
/alimentos/novo                 # Cadastrar alimento

/programas                      # Lista programas
/programas/novo                 # Criar programa
/programas/:id                  # Editar programa
/programas/:id/conteudo         # Gerenciar conteudo
/programas/:id/alunos           # Lista de alunos
/programas/:id/lives            # Sessoes ao vivo

/assinaturas                    # Planos de assinatura
/assinaturas/planos             # Gerenciar planos
/assinaturas/assinantes         # Lista assinantes

/financeiro                     # Dashboard financeiro
/financeiro/pagamentos          # Lista pagamentos
/financeiro/relatorios          # Relatorios

/marketing                      # Campanhas
/marketing/nova-campanha        # Criar campanha

/whatsapp                       # Configuracao
/configuracoes                  # Configuracoes gerais
/minha-conta                    # Perfil do profissional
```

---

# PARTE 6: APP DO PACIENTE

## 6.1 Telas do App

```
/login                          # Login
/home                           # Dashboard do paciente

/plano                          # Plano alimentar atual
/plano/refeicao/:id             # Detalhes da refeicao
/plano/receita/:id              # Ver receita

/diario                         # Diario alimentar
/diario/registrar               # Nova entrada
/diario/foto                    # Registrar com foto

/progresso                      # Graficos de evolucao
/progresso/peso                 # Historico peso
/progresso/medidas              # Historico medidas
/progresso/fotos                # Fotos antes/depois

/agua                           # Controle de agua

/receitas                       # Biblioteca de receitas
/receitas/:id                   # Ver receita

/lista-compras                  # Lista de compras
/lista-compras/:id              # Lista especifica

/programa                       # Programa inscrito
/programa/modulo/:id            # Modulo
/programa/aula/:id              # Aula
/programa/comunidade            # Chat do grupo
/programa/lives                 # Proximas lives

/consultas                      # Minhas consultas
/consultas/agendar              # Agendar nova
/consultas/:id                  # Detalhes

/mensagens                      # Chat com nutri

/perfil                         # Meu perfil
/perfil/dados                   # Editar dados
/perfil/assinatura              # Minha assinatura
```

## 6.2 Notificacoes Push

```
- Lembrete de refeicao (horarios do plano)
- Lembrete de agua (configuravel)
- Lembrete de pesagem semanal
- Consulta proxima (24h, 2h)
- Nova mensagem do nutri
- Novo conteudo no programa
- Live comecando
- Motivacional diario
```

---

# PARTE 7: AUTOMACOES WHATSAPP

## 7.1 Lembretes de Consulta
```
24h antes:
"Ola {{patient_name}}! Amanha temos consulta agendada:
Data: {{date}} as {{time}}
{{if online}}Link: {{meeting_url}}{{endif}}

Confirma presenca? Responda SIM ou NAO."

2h antes:
"Lembrete: sua consulta e em 2 horas!
{{if online}}Acesse pelo link: {{meeting_url}}{{endif}}
Ate ja!"
```

## 7.2 Envio de Plano Alimentar
```
"{{patient_name}}, seu plano alimentar esta pronto!

Acesse pelo app ou clique no link:
{{meal_plan_link}}

Qualquer duvida sobre o plano, me manda mensagem!

Bora comecar?"
```

## 7.3 Check-in Semanal
```
Domingo, 20h:
"Oi {{patient_name}}! Como foi sua semana?

De 1 a 10, como foi sua aderencia ao plano?
Responda com o numero."

Apos resposta:
"Entendi! {{motivational_message}}

Pesou essa semana? Me manda seu peso atual."
```

## 7.4 Lembrete de Pesagem
```
Segunda, 7h:
"Bom dia {{patient_name}}!

Lembrete: e dia de pesagem!
Pese em jejum, apos ir ao banheiro.

Me manda o peso quando puder."
```

## 7.5 Motivacional Diario
```
Mensagens rotativas, 7h:
"Bom dia! Lembre-se: cada refeicao e uma nova chance de fazer escolhas saudaveis."

"Bom dia! Voce ja esta no caminho certo. Continue firme!"

"Bom dia! Pequenos progressos somam grandes resultados. Vamos em frente!"
```

## 7.6 Reativacao de Inativos
```
30 dias sem interacao:
"Oi {{patient_name}}, tudo bem?

Percebi que faz um tempo que nao nos falamos.
Como estao as coisas? Precisa de ajuda?

Se quiser remarcar uma consulta, e so responder AGENDAR."
```

## 7.7 Aniversario
```
"Feliz aniversario {{patient_name}}! 🎂

Desejo um dia especial!

Presente: 20% de desconto na proxima consulta.
Codigo: NIVER{{year}}

Valido por 7 dias."
```

## 7.8 Lembrete de Agua
```
Configuravel, ex: 10h, 14h, 18h:
"💧 Hora de beber agua!

Ja bebeu quantos copos hoje?
Meta: {{daily_goal}}ml"
```

---

# PARTE 8: INTEGRACAO COM BALANCAS

## 8.1 Balancas Compativeis

```
InBody:
- API disponivel
- Sincronizacao automatica
- Dados de bioimpedancia completos

Tanita:
- Bluetooth
- App proprio com export

Omron:
- Bluetooth
- Integracao com Apple Health / Google Fit

Xiaomi Mi Scale:
- Bluetooth
- Integracao via Mi Fit

Garmin Index:
- WiFi sync
- API Garmin Connect
```

## 8.2 Integracao via Apps de Saude

```
Apple HealthKit:
- Peso
- IMC
- % Gordura
- Medidas

Google Fit:
- Peso
- Passos
- Exercicios

Samsung Health:
- Peso
- Composicao corporal

Strava / Nike Run:
- Exercicios
- Calorias gastas
```

---

# PARTE 9: DOCKER COMPOSE PRODUCAO

```yaml
# docker-compose.prod.yml
services:
  postgres:
    image: postgres:15-alpine
    container_name: nutri360-postgres
    restart: always
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
    networks:
      - nutri360-network

  redis:
    image: redis:7-alpine
    container_name: nutri360-redis
    restart: always
    command: redis-server --appendonly yes --maxmemory 256mb
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
    networks:
      - nutri360-network

  evolution-api:
    image: evoapicloud/evolution-api:v2.3.7
    container_name: nutri360-evolution
    restart: always
    environment:
      - SERVER_URL=${EVOLUTION_PUBLIC_URL}
      - AUTHENTICATION_TYPE=apikey
      - AUTHENTICATION_API_KEY=${EVOLUTION_API_KEY}
      - DATABASE_ENABLED=true
      - DATABASE_PROVIDER=postgresql
      - DATABASE_CONNECTION_URI=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}?schema=evolution
      - CACHE_REDIS_ENABLED=true
      - CACHE_REDIS_URI=redis://redis:6379
      - WEBHOOK_GLOBAL_URL=http://api:3001/api/webhooks/whatsapp
      - WEBHOOK_GLOBAL_ENABLED=true
    volumes:
      - evolution_instances:/evolution/instances
      - evolution_store:/evolution/store
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost:8080/ || exit 1"]
      interval: 10s
      start_period: 30s
    networks:
      - nutri360-network

  api:
    build:
      context: .
      dockerfile: docker/api/Dockerfile
      target: production
    container_name: nutri360-api
    restart: always
    environment:
      - NODE_ENV=production
      - PORT=3001
      - DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
      - REDIS_URL=redis://redis:6379
      - JWT_SECRET=${JWT_SECRET}
      - EVOLUTION_API_URL=http://evolution-api:8080
      - EVOLUTION_API_KEY=${EVOLUTION_API_KEY}
      - FRONTEND_URL=${FRONTEND_URL}
      - STRIPE_SECRET_KEY=${STRIPE_SECRET_KEY}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - nutri360-network

  web:
    build:
      context: .
      dockerfile: docker/web/Dockerfile
      target: production
      args:
        - NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}
    container_name: nutri360-web
    restart: always
    depends_on:
      - api
    networks:
      - nutri360-network

  nginx:
    image: nginx:alpine
    container_name: nutri360-nginx
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./docker/nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./docker/nginx/certs:/etc/nginx/certs:ro
    depends_on:
      - web
      - api
    networks:
      - nutri360-network

networks:
  nutri360-network:
    driver: bridge

volumes:
  postgres_data:
  redis_data:
  evolution_instances:
  evolution_store:
```

---

# PARTE 10: CHECKLIST DE IMPLEMENTACAO

## Fase 1: Foundation (MVP)
- [ ] Setup monorepo pnpm
- [ ] Docker Compose dev/prod
- [ ] Schema Prisma basico
- [ ] Auth (login/registro)
- [ ] CRUD Pacientes
- [ ] Dashboard basico

## Fase 2: Avaliacao Nutricional
- [ ] Formulario de anamnese
- [ ] Antropometria
- [ ] Bioimpedancia (manual)
- [ ] Calculo GET/TMB/Macros
- [ ] Historico de avaliacoes

## Fase 3: Plano Alimentar
- [ ] Banco de alimentos (TACO)
- [ ] Criacao de planos
- [ ] Refeicoes e opcoes
- [ ] Calculo nutricional
- [ ] Geracao PDF
- [ ] Lista de compras

## Fase 4: Receitas
- [ ] Cadastro de receitas
- [ ] Calculo nutricional
- [ ] Fotos e videos
- [ ] Biblioteca compartilhada

## Fase 5: Agenda
- [ ] Calendario
- [ ] Agendamento
- [ ] Teleconsulta (Zoom/Meet)
- [ ] Lembretes automaticos

## Fase 6: App do Paciente
- [ ] Login
- [ ] Ver plano alimentar
- [ ] Diario alimentar
- [ ] Registro de peso
- [ ] Registro de agua
- [ ] Fotos de progresso
- [ ] Notificacoes push

## Fase 7: WhatsApp
- [ ] Integracao Evolution
- [ ] Templates de mensagens
- [ ] Envio de plano
- [ ] Check-in semanal
- [ ] Automacoes

## Fase 8: Programas e Grupos
- [ ] Criar programa
- [ ] Modulos e aulas
- [ ] Matriculas
- [ ] Progresso
- [ ] Lives

## Fase 9: Assinaturas
- [ ] Planos
- [ ] Cobranca recorrente (Stripe)
- [ ] Portal do assinante

## Fase 10: Analytics
- [ ] Dashboard
- [ ] Relatorios
- [ ] Metricas de retencao

---

# PARTE 11: MODELO DE ESCALA - RESUMO

```
NIVEL 1: Consulta Individual
├── Primeira consulta: R$ 300-500
├── Retorno: R$ 150-250
├── Limite: ~40 pacientes/mes
└── Receita max: ~R$ 15.000/mes

NIVEL 2: Online + Grupos
├── Teleconsulta: R$ 200-350
├── Grupo (20 pessoas): R$ 200/pessoa
├── Limite: ~60 pacientes + grupos
└── Receita max: ~R$ 25.000/mes

NIVEL 3: Programas
├── Curso gravado: R$ 497-997
├── Desafio 21 dias: R$ 197-297
├── Sem limite de alunos
└── Receita potencial: R$ 50.000+/mes

NIVEL 4: Assinatura
├── Plano mensal: R$ 49-149
├── 500 assinantes = R$ 25.000-75.000/mes
├── Receita recorrente e previsivel
└── Churn management essencial

NIVEL 5: Franquia/Metodo
├── Licenciamento: R$ 5.000-20.000/nutri
├── Royalties: 5-10% do faturamento
├── Escala exponencial
└── Marca propria consolidada
```

---

# PARTE 12: DIFERENCIAIS COMPETITIVOS

1. **Plano alimentar visual e moderno** (nao apenas PDF)
2. **App do paciente completo** com diario e progresso
3. **WhatsApp nativo** para engajamento continuo
4. **Programas e grupos** para escalar
5. **Assinaturas** para receita recorrente
6. **Integracao com balancas** para dados automaticos
7. **Calculo automatico** de calorias e macros
8. **Biblioteca de receitas** com nutricao
9. **Check-in semanal automatizado**
10. **Dashboard de resultados** para mostrar valor

---

# PARTE 13: IDEIAS ADICIONAIS

## 13.1 Marketplace de Produtos
- Suplementos recomendados
- Comissao por venda
- Parcerias com marcas

## 13.2 IA para Sugestoes
- Sugerir alimentos baseado em preferencias
- Montar plano automaticamente
- Analisar diario alimentar

## 13.3 Gamificacao
- Pontos por aderencia
- Badges de conquistas
- Ranking de grupos
- Desafios semanais

## 13.4 Telemedicina Integrada
- Parceria com medicos
- Exames online
- Receitas digitais

## 13.5 Calculo de Custo
- Custo do plano alimentar
- Comparativo com alimentacao anterior
- ROI de saude

## 13.6 Comunidade
- Forum de duvidas
- Grupos por objetivo
- Success stories

## 13.7 White Label
- Sistema para outras nutricionistas
- Marca propria delas
- Split de receita

---

*Documento gerado em 05/01/2026*
*Baseado no projeto Bela360*
