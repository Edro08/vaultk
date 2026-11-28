# Design Specification — Vaultk

## 1. Design Artifacts in `docs/mockups/` & `docs/specs/`
- Interactive Mockup Shell (`docs/mockups/`): [`../mockups/index.html`](../mockups/index.html)
- Design Tokens (Snow & Electric Indigo / Electric Indigo & Obsidian OLED): [`../mockups/tokens.css`](../mockups/tokens.css)
- Shared Vaultk Material 3 Screen Primitives: [`../mockups/vaultk.css`](../mockups/vaultk.css)

### Screen & Platform Inventory
| Screen | File | Viewports | Contextual Sub-States / Actions |
| :--- | :--- | :--- | :--- |
| `01 · Desbloquear` | [`../mockups/screens/01-unlock.html`](../mockups/screens/01-unlock.html) | Mobile, Tablet | Vault seleccionado, Descifrando (cronómetro Argon2id), Sin vault, Llave incorrecta (toast) |
| `02 · Abrir Vault` | [`../mockups/screens/02-open-vault.html`](../mockups/screens/02-open-vault.html) | Mobile, Tablet | Fuentes y recientes, Sin recientes, Vault no disponible (dialog), Quitar de recientes (dialog) |
| `03 · Archivos Locales` | [`../mockups/screens/03-local-picker.html`](../mockups/screens/03-local-picker.html) | Mobile, Tablet | Explorador, Búsqueda, Cargando, Vacío, Sin permiso |
| `04 · OneDrive` | [`../mockups/screens/04-onedrive.html`](../mockups/screens/04-onedrive.html) | Mobile, Tablet | Explorar Drive, Sin conectar (MSAL), Detalles (Bottom Sheet), Menú OneDrive, Error red |
| `05 · Copias sin Conexión` | [`../mockups/screens/05-cloud-copies.html`](../mockups/screens/05-cloud-copies.html) | Mobile, Tablet | Copias listas (con log sin secretos), Conflicto (local vs remoto), Sincronizando, Vacío, Eliminar copia (dialog) |
| `06 · Contenido del Vault` | [`../mockups/screens/06-vault-content.html`](../mockups/screens/06-vault-content.html) | Mobile, Tablet | Bóveda, Grupos (Bottom Sheet), Estado Cloud (dialog), Guardando KDBX (dialog), Menú Vault, Grupo vacío |
| `07 · Detalle de Entrada` | [`../mockups/screens/07-entry-detail.html`](../mockups/screens/07-entry-detail.html) | Mobile, Tablet | Credenciales + TOTP, Contraseña visible, Notas y Propiedades desplegadas, Eliminar entrada (dialog) |
| `08 · Formulario de Entrada` | [`../mockups/screens/08-entry-form.html`](../mockups/screens/08-entry-form.html) | Mobile, Tablet | Formulario (general + avanzado), Campo personalizado (dialog), Descartar cambios (dialog), Validación |
| `09 · Generador` | [`../mockups/screens/09-generator.html`](../mockups/screens/09-generator.html) | Mobile, Tablet | Contraseña generada (regla + entropía), Oculta, Sin tipos activos (error) |
| `10 · Ajustes` | [`../mockups/screens/10-settings.html`](../mockups/screens/10-settings.html) | Mobile, Tablet | Preferencias, Bloqueo automático (dialog), Portapapeles (dialog) |

## 2. Experience & Interface Breakdown
### UI / Visual Layout & Design System
- **Paletas oficiales (extraídas de `ui/theme/Color.kt` y `Theme.kt`)**:
  - **Modo Oscuro — Electric Indigo & Obsidian (OLED)**: fondo `#000000` (`PureBlack`), tarjetas `#131316` (`VaultObsidian`), campos `#1A1A1E` / `#0D0D10`, borde sutil `#23222B`, borde interactivo `#332763`, primario `#582BF5` (`VaultIndigo`), secundario/iconos `#C185FC` (`VaultLavender`), cajas de icono `#1E1738`, píldora de navegación `#221846`.
  - **Modo Claro — Snow & Electric Indigo**: fondo `#F8F9FB` (`LightBackground`), tarjetas `#FFFFFF` (`LightSurface`), campos `#F4F4F6`, borde `#E5E7EB`, borde interactivo `#E4D7FC`, primario `#582BF5`, cajas de icono `#F0EBFE`, píldora de navegación `#EDE8FE`, texto `#09090B` / `#6B7280`.
  - **Feedback semántico**: éxito `#10B981` / `#44DB98` (sync cloud), error `#EF4444`, advertencia `#FBBF24`.
- **Tipografía y forma (`Type.kt` & `Dimensions.kt`)**:
  - Escala tipográfica Material 3 (`28sp` headline, `22sp` titleLarge, `18sp` titleMedium, `16sp` bodyLarge, `14sp` bodyMedium/labelLarge, `12sp` labelMedium) con fuente monoespaciada para contraseñas, códigos TOTP, cronómetro de apertura/guardado y UUIDs.
  - Espaciado base `4 / 8 / 12 / 16 / 24 / 32 dp` y radios `8 / 12 / 16 / 20 / 28 dp`.

### Navigation Flow
```text
[01 · Desbloquear] ──(Cambiar vault)──► [02 · Abrir Vault]
        │                                    ├──► [03 · Archivos Locales]
        │ (Desbloquear / Huella)             ├──► [04 · OneDrive] ──(Detalles Sheet)
        ▼                                    └──► [05 · Copias sin Conexión]
[06 · Contenido del Vault]
        ├──(Selector grupo)──► GroupPickerSheet (overlay)
        ├──(Estado cloud)────► CloudStatusDialog (overlay)
        ├──(FAB +)───────────► [08 · Formulario de Entrada] ──► [09 · Generador]
        └──(Entrada)─────────► [07 · Detalle de Entrada] ──(Editar)──► [08 · Formulario de Entrada]

Bottom Navigation (global): Vault | [09 · Generador] | [10 · Ajustes]
```

## 3. User Review & Decisions (`Gate 1`)
- **Date**: 2026-11-28
- **Approved by User**: Docs Mode (Reverse-Documented from existing Jetpack Compose UI)
- **Agreed Adjustments**:
  - Mockups reflejan fielmente las 10 pantallas reales de Vaultk en `app/src/main/java/com/edro08/vaultk/ui/screen/`, sus diálogos, bottom sheets, tema Claro/Oscuro OLED y navegación interactiva offline.
