<template>
  <el-card class="sy-kapian sy-jianju-shang">
    <template #header>
      <div class="sy-mokuaitoubu">
        <span class="sy-mokuaibiaoti">链式结构图谱</span>
        <span class="tujing-shuoming">按高度顺序展示区块哈希衔接</span>
      </div>
    </template>
    <div class="tulun-quyu">
      <div
        v-for="qukuai in qukuaiLiebiao"
        :key="qukuai.hash"
        class="qukuai-jiedian"
        :class="{ 'jiedian-yichang': !lianYouxiao }"
        :title="`区块 #${qukuai.index} · ${qukuai.hash}`"
      >
        <span class="jiedian-haoma">{{ qukuai.index }}</span>
        <span class="jiedian-haxi sy-dengkuan">{{ syDuanHaxi(qukuai.hash, 6, 4) }}</span>
      </div>
      <el-empty v-if="qukuaiLiebiao.length === 0" description="暂无区块" :image-size="60" />
    </div>
  </el-card>
</template>

<script setup>
import { syDuanHaxi } from '../../gongju/syGeshihua.js';

defineProps({
  qukuaiLiebiao: { type: Array, default: () => [] },
  lianYouxiao: { type: Boolean, default: true },
});
</script>

<style scoped>
.tujing-shuoming {
  font-size: 12px;
  color: var(--sy-cizi);
}
.tulun-quyu {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  min-height: 60px;
}
.qukuai-jiedian {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  padding: 8px 12px;
  border-radius: 10px;
  background-color: rgba(0, 122, 255, 0.08);
  border: 1px solid rgba(0, 122, 255, 0.18);
  transition: transform 0.2s var(--sy-tanxing-quxian);
  cursor: default;
}
.qukuai-jiedian:hover {
  transform: translateY(-2px);
}
.jiedian-haoma {
  font-size: 15px;
  font-weight: 700;
  color: #007aff;
}
.jiedian-haxi {
  font-size: 10px;
  color: var(--sy-cizi);
}
.jiedian-yichang {
  background-color: rgba(255, 59, 48, 0.08);
  border-color: rgba(255, 59, 48, 0.25);
}
.jiedian-yichang .jiedian-haoma {
  color: #d92d20;
}
</style>
