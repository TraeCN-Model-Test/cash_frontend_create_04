<template>
  <el-dialog
    :visible="visible"
    @update:visible="handleVisibleChange"
    :title="modalTitle"
    width="500px"
    :before-close="handleClose"
    :close-on-click-modal="false"
  >
    <el-form
      ref="formRef"
      :model="formData"
      :rules="formRules"
      label-width="100px"
      class="create-form"
    >
      <!-- 待办事项表单 -->
      <template v-if="type === 'todo'">
        <el-form-item label="内容" prop="content">
          <el-input
            v-model="formData.content"
            placeholder="请输入待办内容（最多150个汉字）"
            type="textarea"
            :rows="3"
            maxlength="150"
            show-word-limit
          />
        </el-form-item>
        
        <el-form-item label="分类" prop="category">
          <el-input
            v-model="formData.category"
            placeholder="请输入分类（最多6个汉字）"
            maxlength="6"
            show-word-limit
          />
        </el-form-item>
        
        <el-form-item label="标签" prop="tags">
          <el-input
            v-model="formData.tags"
            placeholder="请输入标签，多个用逗号分隔（最多6个汉字）"
            maxlength="6"
            show-word-limit
          />
        </el-form-item>
        
        <el-form-item label="截止时间" prop="deadline">
          <el-date-picker
            v-model="formData.deadline"
            type="datetime"
            placeholder="选择截止时间"
            value-format="YYYY-MM-DD HH:mm:ss"
            style="width: 100%"
          />
        </el-form-item>
      </template>
      
      <!-- 交易记录表单 -->
      <template v-if="type === 'transaction'">
        <el-form-item label="交易类型" prop="transaction_type">
          <el-select
            v-model="formData.transaction_type"
            placeholder="请选择交易类型"
            style="width: 100%"
          >
            <el-option label="收入" value="income" />
            <el-option label="支出" value="expense" />
          </el-select>
        </el-form-item>
        
        <el-form-item label="金额" prop="amount">
          <el-input-number
            v-model="formData.amount"
            :min="0.01"
            :precision="2"
            placeholder="请输入金额"
            style="width: 100%"
          />
        </el-form-item>
        
        <el-form-item label="分类" prop="category">
          <el-input
            v-model="formData.category"
            placeholder="请输入分类（最多6个汉字）"
            maxlength="6"
            show-word-limit
          />
        </el-form-item>
        
        <el-form-item label="标签" prop="tags">
          <el-input
            v-model="formData.tags"
            placeholder="请输入标签，多个用逗号分隔（最多6个汉字）"
            maxlength="6"
            show-word-limit
          />
        </el-form-item>
        
        <el-form-item label="备注" prop="notes">
          <el-input
            v-model="formData.notes"
            placeholder="请输入备注（最多150个汉字）"
            type="textarea"
            :rows="3"
            maxlength="150"
            show-word-limit
          />
        </el-form-item>
        
        <el-form-item label="交易时间" prop="created_at">
          <el-date-picker
            v-model="formData.created_at"
            type="datetime"
            placeholder="选择交易时间"
            value-format="YYYY-MM-DD HH:mm:ss"
            style="width: 100%"
          />
        </el-form-item>
      </template>
    </el-form>
    
    <template #footer>
      <el-button @click="handleClose">取消</el-button>
      <el-button
        type="primary"
        @click="handleSubmit"
        :loading="submitting"
        :disabled="submitting"
      >
        确定
      </el-button>
    </template>
  </el-dialog>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { ElMessage } from 'element-plus'

const props = defineProps({
  visible: {
    type: Boolean,
    default: false
  },
  type: {
    type: String,
    required: true,
    validator: (value) => ['todo', 'transaction'].includes(value)
  },
  onSubmit: {
    type: Function,
    required: true
  },
  onClose: {
    type: Function,
    default: () => {}
  }
})

const emit = defineEmits(['update:visible'])

const formRef = ref(null)
const submitting = ref(false)

// 表单数据
const formData = ref({
  // 待办事项字段
  content: '',
  category: '',
  tags: '',
  deadline: '',
  // 交易记录字段
  transaction_type: '',
  amount: null,
  notes: '',
  created_at: ''
})

// 表单验证规则
const formRules = computed(() => {
  const baseRules = {
    category: [
      { required: true, message: '请输入分类', trigger: 'blur' },
      { max: 6, message: '分类不能超过6个汉字', trigger: 'blur' }
    ],
    tags: [
      { max: 6, message: '标签不能超过6个汉字', trigger: 'blur' }
    ]
  }
  
  if (props.type === 'todo') {
    return {
      ...baseRules,
      content: [
        { required: true, message: '请输入待办内容', trigger: 'blur' },
        { max: 150, message: '内容不能超过150个汉字', trigger: 'blur' }
      ]
    }
  } else if (props.type === 'transaction') {
    return {
      ...baseRules,
      transaction_type: [
        { required: true, message: '请选择交易类型', trigger: 'change' }
      ],
      amount: [
        { required: true, message: '请输入金额', trigger: 'blur' },
        { type: 'number', min: 0.01, message: '金额必须大于0', trigger: 'blur' }
      ],
      notes: [
        { max: 150, message: '备注不能超过150个汉字', trigger: 'blur' }
      ]
    }
  }
  
  return baseRules
})

// 模态框标题
const modalTitle = computed(() => {
  return props.type === 'todo' ? '创建待办事项' : '创建交易记录'
})

// 重置表单
const resetForm = () => {
  formData.value = {
    content: '',
    category: '',
    tags: '',
    deadline: '',
    transaction_type: '',
    amount: null,
    notes: '',
    created_at: ''
  }
  
  if (formRef.value) {
    formRef.value.resetFields()
  }
}

// 监听props.visible变化，当显示时重置表单
watch(
  () => props.visible,
  (newVisible) => {
    if (newVisible) {
      resetForm()
    }
  }
)

// 处理提交
const handleSubmit = async () => {
  if (!formRef.value) return
  
  try {
    await formRef.value.validate()
    
    submitting.value = true
    
    // 准备提交数据
    const submitData = { ...formData.value }
    
    // 待办事项默认状态为todo
    if (props.type === 'todo') {
      submitData.status = 'todo'
      submitData.transaction_id = null
      
      // 如果没有设置截止时间，移除该字段
      if (!submitData.deadline) {
        delete submitData.deadline
      }
    } else if (props.type === 'transaction') {
      // 处理金额符号（支出为负数）
      if (submitData.transaction_type === 'expense' && submitData.amount > 0) {
        submitData.amount = -submitData.amount
      }
      
      // 如果没有设置交易时间，使用当前时间
      if (!submitData.created_at) {
        submitData.created_at = new Date().toISOString().slice(0, 19).replace('T', ' ')
      }
    }
    
    // 调用父组件的提交方法
    await props.onSubmit(submitData)
    
    // 提交成功后关闭模态框
    handleClose()
    
    ElMessage.success(props.type === 'todo' ? '待办事项创建成功' : '交易记录创建成功')
  } catch (error) {
    console.error('提交失败:', error)
    
    if (error.message && error.message.includes('验证失败')) {
      // 表单验证失败，已经有错误提示
      return
    }
    
    ElMessage.error(props.type === 'todo' ? '待办事项创建失败' : '交易记录创建失败')
  } finally {
    submitting.value = false
  }
}

// 处理可见性变化
const handleVisibleChange = (newVisible) => {
  emit('update:visible', newVisible)
}

// 处理关闭
const handleClose = () => {
  resetForm()
  emit('update:visible', false)
  props.onClose()
}
</script>

<style scoped>
.create-form {
  margin-top: 20px;
}

:deep(.el-textarea__inner),
:deep(.el-input__inner) {
  border-radius: 4px;
}

:deep(.el-form-item__error) {
  font-size: 12px;
}
</style>