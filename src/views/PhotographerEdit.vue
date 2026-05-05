<template>
  <div class="container mt-4">
    <h2>{{ isEdit ? 'Редактирование фотографа' : 'Добавление фотографа' }}</h2>

    <form @submit.prevent="save">
      <div class="mb-3">
        <label class="form-label">Имя</label>
        <input v-model="form.name"
               class="form-control"
               required />
      </div>

      <div class="mb-3">
        <label class="form-label">Тип съёмки</label>
        <select v-model="form.typeId" class="form-select">
          <option disabled value="">Выберите тип</option>
          <option v-for="t in types" :key="t.id" :value="t.id">
            {{ t.name }}
          </option>
        </select>
      </div>

      <button class="btn btn-success">
        Сохранить
      </button>

      <button type="button"
              class="btn btn-secondary ms-2"
              @click="$router.push('/photographers')">
        Назад
      </button>
    </form>
  </div>
</template>

<script>
import { mapState } from 'vuex'

export default {
  data() {
    return {
      form: {
        name: '',
        typeId: ''
      }
    }
  },

  computed: {
    ...mapState(['photographers']),
    ...mapState(['types']),
    isEdit() {
      return !!this.$route.params.id
    }
  },

  mounted() {
    if (this.isEdit) {
      const p = this.photographers.find(p => p.id == this.$route.params.id)
      if (p) this.form = { ...p }
    }
  },

  methods: {
    save() {
      const url = this.isEdit ? '/update-item' : '/add-item'

      fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(this.form)
      })
          .then(() => {
            alert('Запрос отправлен')
            this.$router.push('/photographers')
          })
    }
  }
}
</script>