<template>
  <main class="app-shell">
    <section class="comments-wrap">
      <article v-for="comment in comments" :key="comment.id" class="comment-group">
        <CommentItem
          :item="comment"
          :current-user="currentUser"
          :avatar-map="avatarMap"
          :icon-delete="iconDelete"
          :icon-edit="iconEdit"
          :icon-minus="iconMinus"
          :icon-plus="iconPlus"
          :icon-reply="iconReply"
          :is-editing="editingId === comment.id"
          :editing-content="comment.content"
          @vote="updateScore(comment, $event)"
          @reply="openReply(comment.id, $event)"
          @start-edit="beginEdit"
          @save-edit="saveEdit(comment.id, $event)"
          @delete="deleteComment(comment.id)"
        />

        <div v-if="comment.replies.length" class="replies-wrap">
          <CommentItem
            v-for="reply in comment.replies"
            :key="reply.id"
            :item="reply"
            :current-user="currentUser"
            :avatar-map="avatarMap"
            :icon-delete="iconDelete"
            :icon-edit="iconEdit"
            :icon-minus="iconMinus"
            :icon-plus="iconPlus"
            :icon-reply="iconReply"
            :is-reply="true"
            :replying-to="reply.replyingTo"
            :is-editing="editingId === reply.id"
            :editing-content="reply.content"
            @vote="updateScore(reply, $event)"
            @reply="openReply(comment.id, $event)"
            @start-edit="beginEdit"
            @save-edit="saveEdit(reply.id, $event)"
            @delete="deleteReply(comment.id, reply.id)"
          />
        </div>

        <CommentComposer
          v-if="replyTarget && replyTarget.commentId === comment.id"
          v-model="replyDraft"
          :avatar-src="avatarMap[currentUser.username]"
          :avatar-alt="currentUser.username"
          :placeholder="`Reply to @${replyTarget.replyTo}`"
          button-text="Reply"
          extra-class="reply-composer"
          @submit="submitReply"
        />
      </article>

      <CommentComposer
        v-model="newComment"
        :avatar-src="avatarMap[currentUser.username]"
        :avatar-alt="currentUser.username"
        placeholder="Add a comment..."
        button-text="Send"
        @submit="submitComment"
      />
    </section>
  </main>
</template>

<script>
import seedData from '../data.json'
import amyAvatar from '../images/avatars/image-amyrobson.png'
import juliusAvatar from '../images/avatars/image-juliusomo.png'
import maxAvatar from '../images/avatars/image-maxblagun.png'
import ramsesAvatar from '../images/avatars/image-ramsesmiron.png'
import iconDelete from '../images/icon-delete.svg'
import iconEdit from '../images/icon-edit.svg'
import iconMinus from '../images/icon-minus.svg'
import iconPlus from '../images/icon-plus.svg'
import iconReply from '../images/icon-reply.svg'
import CommentComposer from './components/CommentComposer.vue'
import CommentItem from './components/CommentItem.vue'

export default {
  name: 'App',
  components: {
    CommentComposer,
    CommentItem
  },
  data() {
    const comments = JSON.parse(JSON.stringify(seedData.comments))
    const maxReplyId = comments.flatMap((comment) => comment.replies).reduce((max, reply) => {
      return Math.max(max, reply.id)
    }, 0)

    return {
      comments,
      currentUser: seedData.currentUser,
      nextId: Math.max(maxReplyId, ...comments.map((comment) => comment.id)) + 1,
      newComment: '',
      replyDraft: '',
      replyTarget: null,
      editingId: null,
      avatarMap: {
        amyrobson: amyAvatar,
        juliusomo: juliusAvatar,
        maxblagun: maxAvatar,
        ramsesmiron: ramsesAvatar
      },
      iconDelete,
      iconEdit,
      iconMinus,
      iconPlus,
      iconReply
    }
  },
  methods: {
    updateScore(item, delta) {
      item.score = Math.max(0, item.score + delta)
    },
    submitComment() {
      const value = this.newComment.trim()
      if (!value) return

      this.comments.push({
        id: this.nextId++,
        content: value,
        createdAt: 'just now',
        score: 0,
        user: this.currentUser,
        replies: []
      })

      this.newComment = ''
    },
    openReply(commentId, replyTo) {
      this.replyTarget = { commentId, replyTo }
      this.replyDraft = `@${replyTo} `
    },
    submitReply() {
      const value = this.replyDraft.trim()
      if (!value || !this.replyTarget) return

      const cleanedText = value.replace(/^@\S+\s*/, '').trim()
      if (!cleanedText) return

      const targetComment = this.comments.find((comment) => comment.id === this.replyTarget.commentId)
      if (!targetComment) return

      targetComment.replies.push({
        id: this.nextId++,
        content: cleanedText,
        createdAt: 'just now',
        score: 0,
        replyingTo: this.replyTarget.replyTo,
        user: this.currentUser
      })

      this.replyTarget = null
      this.replyDraft = ''
    },
    beginEdit(id) {
      this.editingId = id
    },
    saveEdit(id, content) {
      const value = content.trim()
      if (!value) return

      for (const comment of this.comments) {
        if (comment.id === id) {
          comment.content = value
          this.editingId = null
          return
        }

        const matchedReply = comment.replies.find((reply) => reply.id === id)
        if (matchedReply) {
          matchedReply.content = value
          this.editingId = null
          return
        }
      }
    },
    deleteComment(commentId) {
      if (!window.confirm('Delete this comment?')) return
      this.comments = this.comments.filter((comment) => comment.id !== commentId)
    },
    deleteReply(commentId, replyId) {
      if (!window.confirm('Delete this reply?')) return

      const targetComment = this.comments.find((comment) => comment.id === commentId)
      if (!targetComment) return

      targetComment.replies = targetComment.replies.filter((reply) => reply.id !== replyId)
    }
  }
}
</script>

<style>
:root {
  --purple-600: hsl(238, 40%, 52%);
  --pink-400: hsl(358, 79%, 66%);
  --purple-200: hsl(239, 57%, 85%);
  --pink-200: hsl(357, 100%, 86%);
  --grey-800: hsl(212, 24%, 26%);
  --grey-500: hsl(211, 10%, 45%);
  --grey-100: hsl(223, 19%, 93%);
  --grey-50: hsl(228, 33%, 97%);
  --white: hsl(0, 100%, 100%);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Rubik, sans-serif;
  background: linear-gradient(135deg, #f6f7ff 0%, #eff1f8 100%);
}

.app-shell {
  min-height: 100vh;
  padding: 3rem 1rem;
}

.comments-wrap {
  max-width: 780px;
  margin: 0 auto;
}

.comment-group {
  margin-bottom: 1.25rem;
}

.comment-card,
.composer {
  display: grid;
  gap: 1rem;
  grid-template-columns: auto 1fr;
  background: var(--white);
  border-radius: 10px;
  padding: 1.25rem;
}

.score-box {
  width: 40px;
  min-height: 100px;
  border-radius: 10px;
  background: var(--grey-50);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  padding: 0.7rem 0;
  color: var(--purple-600);
}

.vote-btn {
  border: 0;
  background: transparent;
  cursor: pointer;
  padding: 0.2rem;
}

.comment-body {
  min-width: 0;
}

.comment-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.8rem;
  margin-bottom: 0.8rem;
}

.user-meta {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.65rem;
  color: var(--grey-500);
}

.avatar {
  width: 32px;
  height: 32px;
}

.username {
  color: var(--grey-800);
  font-weight: 700;
}

.you-tag {
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--white);
  background: var(--purple-600);
  padding: 0.15rem 0.45rem;
}

.content {
  margin: 0;
  line-height: 1.55;
  color: var(--grey-500);
  overflow-wrap: anywhere;
}

.mention {
  color: var(--purple-600);
  margin-right: 0.35rem;
}

.actions {
  display: flex;
  gap: 1rem;
}

.action-btn {
  border: 0;
  background: transparent;
  color: var(--purple-600);
  font-weight: 700;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
}

.action-btn.delete {
  color: var(--pink-400);
}

.replies-wrap {
  margin-left: 2.7rem;
  padding-left: 2rem;
  border-left: 2px solid var(--grey-100);
  margin-top: 1rem;
  display: grid;
  gap: 1rem;
}

.composer {
  align-items: start;
  grid-template-columns: auto 1fr auto;
}

.reply-composer {
  margin-top: 1rem;
}

textarea {
  resize: vertical;
  min-height: 90px;
  width: 100%;
  border: 1px solid var(--grey-100);
  border-radius: 8px;
  padding: 0.8rem;
  font: inherit;
}

.primary-btn {
  border: 0;
  border-radius: 8px;
  background: var(--purple-600);
  color: var(--white);
  font-weight: 700;
  text-transform: uppercase;
  padding: 0.75rem 1.35rem;
  cursor: pointer;
}

.editor {
  display: grid;
  gap: 0.8rem;
  justify-items: end;
}

@media (max-width: 960px) {
  .app-shell {
    padding: 2rem 1rem;
  }

  .comments-wrap {
    max-width: 720px;
  }

  .replies-wrap {
    margin-left: 1.5rem;
    padding-left: 1.25rem;
  }
}

@media (max-width: 700px) {
  .app-shell {
    padding: 1rem;
  }

  .comment-card,
  .composer {
    padding: 1rem;
  }

  .comment-card {
    grid-template-columns: 1fr;
    grid-template-areas:
      'body'
      'score';
  }

  .comment-body {
    grid-area: body;
  }

  .comment-head {
    align-items: flex-start;
  }

  .comment-head > .actions,
  .comment-head > .action-btn {
    margin-left: auto;
  }

  .score-box {
    grid-area: score;
    width: 100px;
    min-height: 40px;
    flex-direction: row;
    padding: 0 0.55rem;
  }

  .replies-wrap {
    margin-left: 0;
    padding-left: 1rem;
  }

  .composer {
    grid-template-columns: 1fr 1fr;
    grid-template-areas:
      'textarea textarea'
      'avatar button';
    align-items: center;
  }

  .composer textarea {
    grid-area: textarea;
  }

  .composer .avatar {
    grid-area: avatar;
  }

  .composer .primary-btn {
    grid-area: button;
    justify-self: end;
  }
}

@media (max-width: 480px) {
  .comments-wrap {
    max-width: 100%;
  }

  .score-box {
    width: 92px;
  }

  .user-meta {
    gap: 0.5rem;
    font-size: 0.92rem;
  }

  .action-btn {
    font-size: 0.9rem;
  }

  .primary-btn {
    padding: 0.65rem 1rem;
    font-size: 0.78rem;
  }

  .replies-wrap {
    padding-left: 0.75rem;
    border-left-width: 1px;
  }
}

@media (max-width: 360px) {
  .app-shell {
    padding: 0.75rem;
  }

  .comment-card,
  .composer {
    border-radius: 8px;
    padding: 0.85rem;
  }

  textarea {
    min-height: 80px;
    padding: 0.7rem;
  }

  .comment-head > .actions,
  .comment-head > .action-btn {
    width: 100%;
    justify-content: flex-end;
  }
}
</style>
