<template>
  <article class="comment-card" :class="{ 'reply-card': isReply }">
    <div class="score-box">
      <button type="button" class="vote-btn" @click="$emit('vote', 1)">
        <img :src="iconPlus" alt="Increase score">
      </button>
      <strong>{{ item.score }}</strong>
      <button type="button" class="vote-btn" @click="$emit('vote', -1)">
        <img :src="iconMinus" alt="Decrease score">
      </button>
    </div>

    <div class="comment-body">
      <header class="comment-head">
        <div class="user-meta">
          <img :src="avatarMap[item.user.username]" :alt="item.user.username" class="avatar">
          <span class="username">{{ item.user.username }}</span>
          <span v-if="isOwnComment" class="you-tag">you</span>
          <span class="created-at">{{ item.createdAt }}</span>
        </div>

        <div class="actions" v-if="isOwnComment">
          <button type="button" class="action-btn delete" @click="$emit('delete')">
            <img :src="iconDelete" alt=""> Delete
          </button>
          <button type="button" class="action-btn" @click="$emit('start-edit', item.id)">
            <img :src="iconEdit" alt=""> Edit
          </button>
        </div>

        <button v-else type="button" class="action-btn" @click="$emit('reply', item.user.username)">
          <img :src="iconReply" alt=""> Reply
        </button>
      </header>

      <p v-if="!isEditing" class="content">
        <strong v-if="isReply" class="mention">@{{ replyingTo }}</strong>
        {{ item.content }}
      </p>
      <div v-else class="editor">
        <textarea v-model="editDraft"></textarea>
        <button type="button" class="primary-btn" @click="$emit('save-edit', editDraft)">Update</button>
      </div>
    </div>
  </article>
</template>

<script>
export default {
  name: 'CommentItem',
  props: {
    item: {
      type: Object,
      required: true
    },
    currentUser: {
      type: Object,
      required: true
    },
    avatarMap: {
      type: Object,
      required: true
    },
    iconDelete: {
      type: String,
      required: true
    },
    iconEdit: {
      type: String,
      required: true
    },
    iconMinus: {
      type: String,
      required: true
    },
    iconPlus: {
      type: String,
      required: true
    },
    iconReply: {
      type: String,
      required: true
    },
    isReply: {
      type: Boolean,
      default: false
    },
    replyingTo: {
      type: String,
      default: ''
    },
    isEditing: {
      type: Boolean,
      default: false
    },
    editingContent: {
      type: String,
      default: ''
    }
  },
  emits: ['vote', 'reply', 'start-edit', 'save-edit', 'delete'],
  data() {
    return {
      editDraft: this.editingContent
    }
  },
  computed: {
    isOwnComment() {
      return this.item.user.username === this.currentUser.username
    }
  },
  watch: {
    isEditing(newValue) {
      if (newValue) {
        this.editDraft = this.editingContent
      }
    },
    editingContent(newValue) {
      if (this.isEditing) {
        this.editDraft = newValue
      }
    }
  }
}
</script>
