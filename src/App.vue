<script setup>
import { ref, computed } from 'vue'

const filesData = ref([])
const isDragging = ref(false)
const fileInput = ref(null)

const showPasteModal = ref(false)
const pastedFileName = ref('')
const pastedContent = ref('')

const handlePastedContent = () => {
  if (!pastedContent.value.trim()) return
  
  const name = pastedFileName.value.trim() || `pasted-${filesData.value.length + 1}.env`
  if (!filesData.value.find(f => f.name === name)) {
    const parsed = parseEnvFile(pastedContent.value)
    filesData.value.push({
      name,
      parsed
    })
  }
  showPasteModal.value = false
  pastedFileName.value = ''
  pastedContent.value = ''
}

const parseEnvFile = (text) => {
  const result = {}
  const lines = text.split('\n')
  lines.forEach((line) => {
    line = line.trim()
    if (!line || line.startsWith('#')) return
    const eqIdx = line.indexOf('=')
    if (eqIdx !== -1) {
      const key = line.slice(0, eqIdx).trim()
      let val = line.slice(eqIdx + 1).trim()
      if ((val.startsWith('"') && val.endsWith('"')) || (val.startsWith("'") && val.endsWith("'"))) {
        val = val.slice(1, -1)
      }
      result[key] = val
    }
  })
  return result
}

const handleFiles = async (fileList) => {
  const newFiles = []
  for (let i = 0; i < fileList.length; i++) {
    const file = fileList[i]
    if (!filesData.value.find(f => f.name === file.name)) {
      const text = await file.text()
      const parsed = parseEnvFile(text)
      newFiles.push({
        name: file.name,
        parsed
      })
    }
  }
  filesData.value = [...filesData.value, ...newFiles]
}

const onDrop = (e) => {
  isDragging.value = false
  const files = e.dataTransfer.files
  if (files.length > 0) handleFiles(files)
}

const onFileSelect = (e) => {
  const files = e.target.files
  if (files.length > 0) handleFiles(files)
  if (fileInput.value) fileInput.value.value = '' // reset input
}

const triggerSelect = () => {
  if (fileInput.value) fileInput.value.click()
}

const clearFiles = () => {
  filesData.value = []
}

const removeFile = (name) => {
  filesData.value = filesData.value.filter(f => f.name !== name)
}

const allKeys = computed(() => {
  const keys = new Set()
  filesData.value.forEach(f => {
    Object.keys(f.parsed).forEach(k => keys.add(k))
  })
  return Array.from(keys).sort()
})

const getRowStatus = (key) => {
  if (filesData.value.length === 0) return 'same';
  const values = filesData.value.map(f => f.parsed[key])
  const isMissing = values.some(v => v === undefined)
  if (isMissing) return 'missing'
  
  const isDiff = !values.every(v => v === values[0])
  if (isDiff) return 'diff'
  
  return 'same'
}

const collapsedGroups = ref(new Set())

const toggleGroup = (groupId) => {
  if (collapsedGroups.value.has(groupId)) {
    collapsedGroups.value.delete(groupId)
  } else {
    collapsedGroups.value.add(groupId)
  }
}

const isCollapsed = (groupId) => collapsedGroups.value.has(groupId)

const groupedKeys = computed(() => {
  const groups = {}
  allKeys.value.forEach(key => {
    const parts = key.split('_')
    const service = parts[0] || 'OTHER'
    
    if (!groups[service]) groups[service] = []
    groups[service].push(key)
  })
  return groups
})

const downloadFile = (file) => {
  let content = ''
  for (const service in groupedKeys.value) {
    const keys = groupedKeys.value[service].filter(k => file.parsed[k] !== undefined)
    if (keys.length > 0) {
      content += `\n# --- ${service} ---\n`
      for (const key of keys) {
        const val = String(file.parsed[key])
        if (val.includes(' ') && !val.startsWith('"') && !val.startsWith("'")) {
          content += `${key}="${val}"\n`
        } else {
          content += `${key}=${val}\n`
        }
      }
    }
  }
  const blob = new Blob([content.trim() + '\n'], { type: 'text/plain' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = file.name || 'updated.env'
  a.click()
  URL.revokeObjectURL(url)
}

</script>

<template>
  <div>
    <header class="header">
      <h1>EnvDiff<span class="dot">.</span></h1>
      <p class="subtitle">A premium visualization tool to compare environment files</p>
    </header>

    <main class="main-content">
      <div v-if="filesData.length === 0" class="upload-container glass-panel" 
           :class="{'drag-active': isDragging}"
           @dragover.prevent="isDragging = true"
           @dragleave.prevent="isDragging = false"
           @drop.prevent="onDrop">
        
        <div class="upload-content">
          <div class="upload-icon">
            <svg xmlns="http://www.w3.org/2000/svg" width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" y1="3" x2="12" y2="15"></line></svg>
          </div>
          <h2>Drag & Drop .env files here</h2>
          <p>Or click to browse your files</p>
          <input type="file" ref="fileInput" multiple @change="onFileSelect" style="display: none" />
          <div class="action-buttons">
            <button class="btn-primary mt-4" @click="triggerSelect">Select Files</button>
            <button class="btn-secondary mt-4" @click="showPasteModal = true">Paste Raw Text</button>
          </div>
        </div>
      </div>

      <div v-else class="comparison-container fade-enter-active">
        <div class="actions-bar glass-panel">
          <div class="file-badges">
            <div v-for="file in filesData" :key="file.name" class="file-badge">
              <span>{{ file.name }}</span>
              <button class="download-btn" @click="downloadFile(file)" title="Download updated file">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line></svg>
              </button>
              <button class="remove-btn" @click="removeFile(file.name)">×</button>
            </div>
            
            <input type="file" ref="fileInput" multiple @change="onFileSelect" style="display: none" />
            <button class="add-more-btn" @click="triggerSelect">+ Add File</button>
            <button class="add-more-btn" @click="showPasteModal = true">+ Paste Text</button>
          </div>
          <button class="btn-clear" @click="clearFiles">Clear All</button>
        </div>

        <div class="table-container glass-panel">
          <table v-if="filesData.length > 0" class="diff-table">
            <thead>
              <tr>
                <th class="key-col">VARIABLE KEY</th>
                <th v-for="file in filesData" :key="file.name">{{ file.name }}</th>
              </tr>
            </thead>
            <tbody v-for="(keys, service) in groupedKeys" :key="service">
              <tr class="group-header-row" @click="toggleGroup(service)">
                <td :colspan="filesData.length + 1" class="group-header-cell">
                  <div class="group-label">
                    <span class="chevron" :class="{ 'is-collapsed': isCollapsed(service) }">▼</span>
                    <span class="service-name">{{ service }}</span>
                    <span class="count-badge">{{ keys.length }} variables</span>
                  </div>
                </td>
              </tr>
              <template v-if="!isCollapsed(service)">
                <tr v-for="key in keys" :key="key" :class="`row-${getRowStatus(key)}`">
                  <td class="key-cell">
                    <div class="key-content">
                      <span class="status-indicator" :class="`bg-${getRowStatus(key)}`"></span>
                      {{ key }}
                    </div>
                  </td>
                  <td v-for="file in filesData" :key="file.name" class="value-cell" :class="{'value-missing': file.parsed[key] === undefined}">
                    <input 
                      v-model="file.parsed[key]" 
                      class="editable-input" 
                      :placeholder="file.parsed[key] === undefined ? 'Not defined' : ''" 
                    />
                  </td>
                </tr>
              </template>
            </tbody>
          </table>
        </div>
      </div>
    </main>

    <div v-if="showPasteModal" class="modal-overlay">
      <div class="modal-content glass-panel fade-enter-active">
        <h3>Paste Env Content</h3>
        <input v-model="pastedFileName" placeholder="File Name (e.g. local.env)" class="text-input" />
        <textarea v-model="pastedContent" placeholder="PASTE YOUR ENV CONTENT HERE..." rows="10" class="text-area"></textarea>
        <div class="modal-actions">
          <button class="btn-secondary" @click="showPasteModal = false">Cancel</button>
          <button class="btn-primary" @click="handlePastedContent">Add</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.header {
  text-align: center;
  margin-bottom: 3rem;
}

h1 {
  font-size: 3rem;
  font-weight: 800;
  margin: 0;
  letter-spacing: -1px;
}

.dot {
  color: var(--accent);
}

.subtitle {
  color: var(--text-muted);
  font-size: 1.1rem;
  margin-top: 0.5rem;
}

.upload-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 400px;
  border: 2px dashed var(--border-color);
  transition: all 0.3s ease;
}

.upload-container.drag-active {
  border-color: var(--accent);
  background: rgba(59, 130, 246, 0.1);
  transform: scale(1.02);
}

.upload-content {
  text-align: center;
  padding: 2rem;
}

.upload-icon {
  color: var(--accent);
  margin-bottom: 1.5rem;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-10px); }
  100% { transform: translateY(0px); }
}

.mt-4 {
  margin-top: 1.5rem;
}

.actions-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  margin-bottom: 1.5rem;
}

.file-badges {
  display: flex;
  gap: 1rem;
  align-items: center;
  flex-wrap: wrap;
}

.file-badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid var(--border-color);
  border-radius: 20px;
  font-size: 0.9rem;
}

.download-btn {
  background: none;
  border: none;
  color: var(--accent);
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: color 0.2s;
}
.download-btn:hover {
  color: var(--accent-hover);
}

.remove-btn {
  background: none;
  border: none;
  color: var(--text-muted);
  padding: 0;
  font-size: 1.2rem;
  line-height: 1;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}
.remove-btn:hover {
  color: var(--color-error);
  background: rgba(239, 68, 68, 0.1);
}

.add-more-btn {
  background: none;
  color: var(--accent);
  border: 1px dashed var(--accent);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
}
.add-more-btn:hover {
  background: rgba(59, 130, 246, 0.1);
}

.btn-clear {
  background: rgba(239, 68, 68, 0.1);
  color: var(--color-error);
  padding: 0.5rem 1rem;
}
.btn-clear:hover {
  background: rgba(239, 68, 68, 0.2);
}

.table-container {
  overflow-x: auto;
  padding: 1px; /* To show border properly */
}

.diff-table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
}

.diff-table th, .diff-table td {
  padding: 1rem;
  border-bottom: 1px solid var(--border-color);
}

.diff-table th {
  background: var(--diff-header-bg);
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--text-muted);
  position: sticky;
  top: 0;
}

.diff-table th:first-child {
  border-top-left-radius: 16px;
}
.diff-table th:last-child {
  border-top-right-radius: 16px;
}

.key-col {
  width: 25%;
  min-width: 250px;
}

.key-cell {
  font-family: 'Fira Code', monospace;
  font-size: 0.9rem;
  font-weight: 500;
}

.key-content {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.status-indicator {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.bg-same { background-color: var(--color-success); box-shadow: 0 0 8px rgba(16, 185, 129, 0.5); }
.bg-diff { background-color: var(--color-warning); box-shadow: 0 0 8px rgba(245, 158, 11, 0.5); }
.bg-missing { background-color: var(--color-error); box-shadow: 0 0 8px rgba(239, 68, 68, 0.5); }

.value-cell {
  font-family: 'Fira Code', monospace;
  font-size: 0.85rem;
  word-break: break-all;
  padding: 0.5rem !important;
}

.editable-input {
  width: 100%;
  background: transparent;
  border: 1px solid transparent;
  color: inherit;
  font-family: inherit;
  font-size: inherit;
  padding: 0.5rem;
  border-radius: 4px;
  transition: all 0.2s;
}

.editable-input:hover {
  border-color: rgba(255, 255, 255, 0.1);
  background: rgba(255, 255, 255, 0.05);
}

.editable-input:focus {
  outline: none;
  border-color: var(--accent);
  background: rgba(15, 23, 42, 0.5);
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.2);
}

.editable-input::placeholder {
  color: var(--text-muted);
  font-style: italic;
  opacity: 0.5;
}

.value-missing {
  color: var(--text-muted);
  font-style: italic;
  opacity: 0.5;
}

.row-same td {
  background: rgba(16, 185, 129, 0.02);
}
.row-diff td {
  background: rgba(245, 158, 11, 0.02);
}
.row-missing td {
  background: rgba(239, 68, 68, 0.02);
}

tr:last-child td {
  border-bottom: none;
}

.group-header-row {
  cursor: pointer;
  background: rgba(59, 130, 246, 0.1) !important;
}

.group-header-cell {
  padding: 0.75rem 1rem !important;
}

.group-label {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-weight: 700;
  color: var(--accent);
  text-transform: uppercase;
  letter-spacing: 1px;
  font-size: 0.85rem;
}

.chevron {
  display: inline-block;
  transition: transform 0.2s ease;
  font-size: 0.7rem;
}

.chevron.is-collapsed {
  transform: rotate(-90deg);
}

.count-badge {
  background: rgba(255, 255, 255, 0.05);
  padding: 2px 8px;
  border-radius: 10px;
  font-size: 0.7rem;
  margin-left: auto;
}

.service-name {
  color: var(--text-main);
}

.action-buttons {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(4px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  padding: 2rem;
  width: 90%;
  max-width: 600px;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.modal-content h3 {
  margin: 0;
  font-size: 1.5rem;
}

.text-input, .text-area {
  width: 100%;
  background: rgba(15, 23, 42, 0.5);
  border: 1px solid var(--border-color);
  color: var(--text-main);
  padding: 1rem;
  border-radius: 8px;
  font-family: inherit;
  font-size: 1rem;
}

.text-area {
  font-family: 'Fira Code', monospace;
  resize: vertical;
  min-height: 150px;
}

.text-input:focus, .text-area:focus {
  outline: none;
  border-color: var(--accent);
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.2);
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
}

.btn-secondary {
  background: transparent;
  color: var(--text-main);
  border: 1px solid var(--border-color);
  padding: 0.75rem 1.5rem;
}

.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.1);
}
</style>
