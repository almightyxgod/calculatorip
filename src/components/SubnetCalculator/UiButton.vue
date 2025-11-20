<template>
  <button 
    class="ui-button" 
    :class="`ui-button--${layout}`"
    :disabled="isDisabled" 
    :type="type"
  >
    <slot></slot>
  </button>
</template>

<script>
export default {
  name: 'UiButton',
  props: {
    isDisabled: {
      type: Boolean,
      default: false
    },
    type: {
      type: String,
      default: 'button',
      validator: (value) => ['button', 'submit'].includes(value)
    },
    layout: {
      type: String,
      default: 'primary',
      validator: (value) => ['primary', 'secondary'].includes(value)
    }
  }
}
</script>

<style scoped>
.ui-button {
  padding: 12px 24px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.2s ease;
}

.ui-button:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.ui-button--primary {
  background: #00ff62;
  color: rgb(255, 255, 255);
}

.ui-button--primary:hover:not(:disabled) {
  background: #00ff62;
}

.ui-button--secondary {
  background: #6c757d;
  color: white;
}

.ui-button--secondary:hover:not(:disabled) {
  background: #545b62;
}
</style>