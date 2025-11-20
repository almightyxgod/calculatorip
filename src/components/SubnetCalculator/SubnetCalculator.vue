<template>
  <div class="subnet-calculator">
    <h2>Калькулятор IP</h2>
    
    <form @submit.prevent="calculate" class="calculator-form">
      <div class="form-row">
        <div class="field">
          <label>IP адрес:</label>
          <input
            v-model="ipAddress"
            placeholder="192.168.1.150"
            :class="{ 'error': !isValidIp && ipAddress }"
          />
          <span v-if="!isValidIp && ipAddress" class="error-message">
            Неверный формат IP адреса
          </span>
        </div>

        <div class="field">
          <label>Маска подсети:</label>
          <select v-model="selectedMask">
            <option v-for="option in maskOptions" :key="option" :value="option">
              {{ option }}
            </option>
          </select>
        </div>
      </div>

      <div class="form-actions">
        <button
          type="submit"
          :disabled="!isFormValid"
          class="btn btn-primary"
        >
          Рассчитать
        </button>
      </div>
    </form>

    <div v-if="results" class="results">
      <h3>Результаты:</h3>
      
      <div class="results-grid">
        <div class="result-item">
          <strong>IP адрес:</strong> {{ results.ip }}
        </div>
        <div class="result-item">
          <strong>Маска:</strong> {{ results.mask }}
        </div>
        <div class="result-item">
          <strong>Адрес сети:</strong> {{ results.networkAddress }}
        </div>
        <div class="result-item">
          <strong>Количество адресов:</strong> {{ results.addressesCount }}
        </div>
      </div>

      <div class="additional-info">
        <div class="info-item">
          <strong>Широковещательный канал:</strong> {{ results.broadcastAddress }}
        </div>
        <div class="info-item">
          <strong>Доступные адреса:</strong> {{ results.firstUsableAddress }} - {{ results.lastUsableAddress }}
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SubnetCalculator',
  data() {
    return {
      ipAddress: '192.168.1.150',
      selectedMask: '255.255.255.0',
      results: null,
      maskOptions: [
        '255.255.255.0',
        '255.255.255.128',
        '255.255.255.192',
        '255.255.255.224',
        '255.255.255.240',
        '255.255.255.248',
        '255.255.255.252',
        '255.255.255.254',
        '255.255.255.255'
      ]
    }
  },
  computed: {
    isValidIp() {
      const ipRegex = /^(\d{1,3}\.){3}\d{1,3}$/
      if (!ipRegex.test(this.ipAddress)) return false
      
      const parts = this.ipAddress.split('.')
      return parts.every(part => {
        const num = parseInt(part)
        return num >= 0 && num <= 255
      })
    },
    isFormValid() {
      return this.isValidIp && this.selectedMask
    }
  },
  methods: {
    calculate() {
      if (!this.isFormValid) return

      const networkAddress = this.calculateNetworkAddress()
      const addressesCount = this.calculateAddressesCount()
      const broadcastAddress = this.calculateBroadcastAddress(networkAddress)
      const firstUsableAddress = this.calculateFirstUsableAddress(networkAddress)
      const lastUsableAddress = this.calculateLastUsableAddress(broadcastAddress)

      this.results = {
        ip: this.ipAddress,
        mask: this.selectedMask,
        networkAddress,
        addressesCount,
        broadcastAddress,
        firstUsableAddress,
        lastUsableAddress
      }
    },

    calculateNetworkAddress() {
      const ipParts = this.ipAddress.split('.').map(Number)
      const maskParts = this.selectedMask.split('.').map(Number)
      
      return ipParts.map((part, i) => part & maskParts[i]).join('.')
    },

    calculateAddressesCount() {
      const maskParts = this.selectedMask.split('.').map(Number)
      const binaryMask = maskParts.map(part => part.toString(2).padStart(8, '0')).join('')
      const zeroBits = binaryMask.split('0').length - 1
      return Math.pow(2, zeroBits)
    },

    calculateBroadcastAddress(networkAddress) {
      const networkParts = networkAddress.split('.').map(Number)
      const maskParts = this.selectedMask.split('.').map(Number)
      
      return networkParts.map((part, i) => {
        const wildcard = 255 - maskParts[i]
        return part | wildcard
      }).join('.')
    },

    calculateFirstUsableAddress(networkAddress) {
      const parts = networkAddress.split('.').map(Number)
      parts[3] += 1
      return parts.join('.')
    },

    calculateLastUsableAddress(broadcastAddress) {
      const parts = broadcastAddress.split('.').map(Number)
      parts[3] -= 1
      return parts.join('.')
    }
  },
  mounted() {
    this.calculate()
  }
}
</script>

<style scoped>
.subnet-calculator {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.calculator-form {
  margin-bottom: 24px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 16px;
}

@media (max-width: 640px) {
  .form-row {
    grid-template-columns: 1fr;
  }
}

.field {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.field label {
  font-weight: bold;
  margin-bottom: 4px;
}

.field input,
.field select {
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

.field input.error {
  border-color: #ff4444;
}

.error-message {
  color: #ff0000;
  font-size: 12px;
}

.form-actions {
  display: flex;
  gap: 12px;
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn-primary {
  background-color: #007bff;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background-color: #0056b3;
}

.btn-primary:disabled {
  background-color: #6c757d;
  cursor: not-allowed;
}

.results {
  padding: 20px;
  background-color: #f8f9fa;
  border-radius: 8px;
  border: 1px solid #dee2e6;
}

.results h3 {
  margin-top: 0;
  margin-bottom: 16px;
  color: #333;
}

.results-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 16px;
}

@media (max-width: 480px) {
  .results-grid {
    grid-template-columns: 1fr;
  }
}

.result-item {
  padding: 8px 0;
}

.additional-info {
  padding-top: 16px;
  border-top: 1px solid #dee2e6;
}

.info-item {
  margin-bottom: 8px;
  padding: 4px 0;
}
</style>