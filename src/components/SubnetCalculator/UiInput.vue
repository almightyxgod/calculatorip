<template>
  <input 
    class="ui-input" 
    :value="modelValue" 
    @input="updateValue" 
    :disabled="isDisabled" 
    :placeholder="placeholder"
  >
</template>

<script>
export default {
  name: 'UiInput',
  props: {
    modelValue: {
      type: String,
      default: ''
    },
    isDisabled: {
      type: Boolean,
      default: false
    },
    placeholder: {
      type: String,
      default: ''
    }
  },
  emits: ['update:modelValue'],
  methods: {
    updateValue(event) {
      this.$emit('update:modelValue', event.target.value)
    }
  }
}
</script>

<style scoped>
.ui-input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
  box-sizing: border-box;
}

.ui-input:disabled {
  background-color: #f5f5f5;
  cursor: not-allowed;
  opacity: 0.6;
}

.ui-input:focus {
  outline: none;
  border-color: #007bff;
}
</style>