<template>
  <div class="content-wrapper">
    <div class="table-wrapper">
      <div class="workzonehead-wrapper">
        <el-button
          type="primary"
          :loading="state.loading"
          @click="refreshAnjuIdMap"
        >
          重新拉取数据
        </el-button>
      </div>
      <el-table
        v-loading="state.loading"
        :data="state.anjuidmap"
        style="width: 100%; height: calc(100vh - 240px)"
        empty-text="暂无安居ID映射数据"
      >
        <el-table-column fixed prop="id" label="ID" min-width="15%" />
        <el-table-column prop="projectName" label="项目名称" min-width="30%" />
        <el-table-column prop="projectID" label="项目ID" min-width="25%" />
        <el-table-column prop="productid" label="商品ID" min-width="25%" />
        <el-table-column prop="updatetime" label="上次拉取时间" min-width="25%">
          <template #default="scope">
            {{ timestamp2datetime(scope.row.updatetime) }}
          </template>
        </el-table-column>
      </el-table>
    </div>
  </div>
</template>

<script setup>
import { onMounted, reactive } from "vue";
import { ElMessage } from "element-plus";
import { timestamp2datetime } from "../../utils";
import request from "../../utils/request";

const state = reactive({
  anjuidmap: [],
  loading: false,
});

const loadAnjuIdMap = async () => {
  const res = await request.post("/getanjuidmap", {});
  if (!res || res.retcode !== "200" || !Array.isArray(res.data)) {
    throw new Error("获取安居ID映射数据失败！");
  }

  state.anjuidmap = res.data;
};

const getAnjuIdMap = async () => {
  state.loading = true;
  try {
    await loadAnjuIdMap();
  } catch (error) {
    state.anjuidmap = [];
    ElMessage.error(`获取安居ID映射数据失败：${error.message}`);
  } finally {
    state.loading = false;
  }
};

const refreshAnjuIdMap = async () => {
  state.loading = true;
  try {
    const res = await request.post("/getfangguandata", {});
    if (!res || res.retcode !== "200") {
      ElMessage.error("同步房管数据失败，未刷新安居ID映射数据！");
      return;
    }

    await loadAnjuIdMap();
  } catch (error) {
    ElMessage.error(`重新拉取安居ID映射数据失败：${error.message}`);
  } finally {
    state.loading = false;
  }
};

onMounted(getAnjuIdMap);
</script>

<style lang="scss" scoped>
.content-wrapper {
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.table-wrapper {
  width: 100%;
}

.workzonehead-wrapper {
  width: 100%;
  height: 64px;
  padding-left: 15px;
  background-color: white;
  display: flex;
  align-items: center;
}
</style>
