## Diagrama Mermaid - Entidade-Relacionamento

```mermaid
erDiagram
    PROFILES ||--o{ MEDICINE : contains
    
    PROFILES {
        int id PK "Identificador único"
        string name "Nome do perfil"
    }
    
    MEDICINE {
        int id PK "Identificador único"
        int profileId FK "Referência ao perfil"
        string medName "Nome do medicamento"
        string medDose "Dose prescrita (ex: 500mg)"
        string medTimes "Horários de administração (JSON array)"
        string imagePath "Caminho da imagem do medicamento"
        string observations "Observações/Notas"
        string daysOfWeek "Dias da semana (JSON array)"
        int maxDoses "Quantidade máxima de doses"
        string takenDoses "Registro de doses tomadas (JSON map)"
    }
```

---

## Estrutura Detalhada

### Entidade: PROFILES
Representa os perfis de usuários que podem usar o aplicativo.

| Campo | Tipo | Restrição | Descrição |
|-------|------|-----------|-----------|
| `id` | INTEGER | PK, AUTO_INCREMENT | Identificador único do perfil |
| `name` | TEXT | NOT NULL | Nome do usuário/perfil |

**Arquivo Fonte:** `lib/db/dbhelper.dart` (linhas 10-30)

---

### Entidade: MEDICINE
Representa os medicamentos cadastrados no sistema, associados a um perfil.

| Campo | Tipo | Restrição | Descrição |
|-------|------|-----------|-----------|
| `id` | INTEGER | PK, AUTO_INCREMENT | Identificador único do medicamento |
| `profileId` | INTEGER | FK → PROFILES.id | Referência ao perfil proprietário |
| `medName` | TEXT | NOT NULL | Nome do medicamento |
| `medDose` | TEXT | - | Dosagem prescrita (ex: "500mg", "2 comprimidos") |
| `medTimes` | TEXT | - | JSON array com horários → `["08:00", "14:00", "20:00"]` |
| `imagePath` | TEXT | - | Caminho local/URI da foto do medicamento |
| `observations` | TEXT | - | Notas e observações do usuário |
| `daysOfWeek` | TEXT | - | JSON array com dias → `["MON", "TUE", "WED", ...]` |
| `maxDoses` | INTEGER | - | Número máximo de doses permitidas |
| `takenDoses` | TEXT | - | JSON map de datas vs doses → `{"2025-09-23": 1, "2025-09-24": 0}` |

**Arquivo Fonte:** `lib/models/medic.dart` (linhas 1-70) + `lib/db/dbhelper.dart` (linhas 10-30)

---

## Relacionamentos

### 1. PROFILES → MEDICINE (1:N)
- **Tipo:** Um-para-Muitos
- **Descrição:** Um perfil pode conter múltiplos medicamentos. Um medicamento pertence a exatamente um perfil.
- **Integridade Referencial:** `FOREIGN KEY (profileId) REFERENCES profiles(id)`
- **Cardinalidade:** `||--o{`
  - `||` = Perfil (lado 1)
  - `o{` = Medicamentos (lado N)

---

## Mapeamento de Classes para Entidades

### Classe: Medicine (`lib/models/medic.dart`)
```dart
class Medicine {
  int? id;                    // MEDICINE.id
  String? medName;            // MEDICINE.medName
  String? medDose;            // MEDICINE.medDose
  List<TimeOfDay>? medTimes;  // MEDICINE.medTimes (serializado)
  String? imagePath;          // MEDICINE.imagePath
  String? observations;       // MEDICINE.observations
  List<String>? daysOfWeek;   // MEDICINE.daysOfWeek (serializado)
  int? maxDoses;              // MEDICINE.maxDoses
  Map<String, int>? takenDoses; // MEDICINE.takenDoses (serializado)
  int? profileId;             // MEDICINE.profileId (FK)
}
```

**Métodos de Conversão:**
- `toMap()` → Serializa para `Map<String, dynamic>`
- `fromMap()` → Desserializa de `Map<String, dynamic>`

### Classe: Profile (`lib/models/profile.dart`)
```dart
class Profile {
  int? id;          // PROFILES.id
  String? name;     // PROFILES.name
}
```

---

## Operações CRUD Mapeadas

### CREATE (Inserir)
```dart
// DatabaseHelper.insertMedicine(Medicine medicine)
INSERT INTO medicine (medName, medDose, medTimes, imagePath, observations, 
                      daysOfWeek, maxDoses, takenDoses, profileId)
VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
```
**Arquivo:** `lib/db/dbhelper.dart` (linhas 50-60)

### READ (Ler)
```dart
// DatabaseHelper.getMedicines(int profileId)
SELECT * FROM medicine WHERE profileId = ?
```
**Arquivo:** `lib/db/dbhelper.dart` (linhas 62-75)

### UPDATE (Atualizar)
```dart
// DatabaseHelper.updateMedicine(Medicine medicine)
UPDATE medicine 
SET medName=?, medDose=?, medTimes=?, imagePath=?, observations=?, 
    daysOfWeek=?, maxDoses=?, takenDoses=?
WHERE id = ?
```
**Arquivo:** `lib/db/dbhelper.dart` (linhas 77-90)

### DELETE (Deletar)
```dart
// DatabaseHelper.deleteMedicine(int id)
DELETE FROM medicine WHERE id = ?
```
**Arquivo:** `lib/db/dbhelper.dart` (linhas 92-100)

---

## SQL - Criação das Tabelas

```sql
CREATE TABLE IF NOT EXISTS profiles(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS medicine(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    medName TEXT,
    medDose TEXT,
    medTimes TEXT,
    imagePath TEXT,
    observations TEXT,
    daysOfWeek TEXT,
    maxDoses INTEGER,
    takenDoses TEXT,
    profileId INTEGER,
    FOREIGN KEY (profileId) REFERENCES profiles(id)
);
```

**Arquivo:** `lib/db/dbhelper.dart` (linhas 15-30)

---

## Notas Técnicas

### Serialização de Dados Complexos
Campos `medTimes`, `daysOfWeek` e `takenDoses` são armazenados como JSON/String no banco de dados SQLite:

- **medTimes:** Array de `TimeOfDay` → Convertido para String `"08:00,14:00,20:00"`
- **daysOfWeek:** Array de Strings → `"MON,TUE,WED"`
- **takenDoses:** Map<String, int> → `'{"2025-09-23":1,"2025-09-24":0}'`

### Chaves Primárias
- Ambas as tabelas usam **AUTO_INCREMENT** para geração de IDs

### Relacionamentos Descobertos
- **Única relação:** PROFILES (1) ↔ MEDICINE (N)
- Não há relacionamentos N:N detectados no código
- Não há tabelas de associação necessárias

---

## Integridade de Dados

| Restrição | Implementação | Arquivo |
|-----------|-----------------|---------|
| Unicidade de ID | PRIMARY KEY AUTOINCREMENT | `dbhelper.dart` |
| Referência do Perfil | FOREIGN KEY | `dbhelper.dart` |
| Não-nulidade | NOT NULL em name | `dbhelper.dart` |
| Tipo de Dados | Validação em Medicine class | `medic.dart` |

---

## Arquivos Fonte Analisados

| Arquivo | Linhas Analisadas | Conteúdo |
|---------|------------------|----------|
| `lib/models/medic.dart` | 1-70 | Classe Medicine (atributos e serialização) |
| `lib/models/profile.dart` | 1-20 | Classe Profile (atributos) |
| `lib/db/dbhelper.dart` | 1-100 | Schema SQL e operações CRUD |
| `lib/main.dart` | 1-150 | Uso de databse e inicialização |
| `lib/home_screen.dart` | 1-700+ | Uso de Medicine model |

---