<template>
  <form class="composer" :class="extraClass" @submit.prevent="$emit('submit')">
    <img :src="avatarSrc" :alt="avatarAlt" class="avatar">
    <textarea
      :value="modelValue"
      :placeholder="placeholder"
      @input="$emit('update:modelValue', $event.target.value)"
    ></textarea>
    <button type="submit" class="primary-btn">{{ buttonText }}</button>
  </form>
</template>

<script>
export default {
  name: 'CommentComposer',
  props: {
    modelValue: {
      type: String,
      default: ''
    },
    avatarSrc: {
      type: String,
      required: true
    },
    avatarAlt: {
      type: String,
      required: true
    },
    placeholder: {
      type: String,
      default: ''
    },
    buttonText: {
      type: String,
      required: true
    },
    extraClass: {
      type: String,
      default: ''
    }
  },
  emits: ['update:modelValue', 'submit']
}
</script>
