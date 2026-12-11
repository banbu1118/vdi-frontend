<template>
  <div class="settings-container">
    <h3 class="settings-page-title">{{ t('settings.title') }}</h3>
    <div class="settings-grid">

    <!-- 修改密码表格 -->
    <div class="settings-card-item">
      <div class="section-header">
        <h3 class="section-title">{{ t('settings.changeAdminPassword') }}</h3>
        <div class="action-buttons">
          <el-button class="save-btn" @click="changePassword">{{ t('settings.saveConfig') }}</el-button>
        </div>
      </div>
      <div class="table-container">
        <table class="settings-table">
          <tbody>
            <tr>
              <td class="col-label">{{ t('settings.oldPassword') }}</td>
              <td class="col-value">
                <el-input v-model="passwordForm.oldPassword" type="password" :placeholder="t('settings.pleaseEnterOldPassword')" show-password />
              </td>
            </tr>
            <tr>
              <td class="col-label">{{ t('settings.newPassword') }}</td>
              <td class="col-value">
                <el-input v-model="passwordForm.newPassword" type="password" :placeholder="t('settings.pleaseEnterNewPassword')" show-password />
              </td>
            </tr>
            <tr>
              <td class="col-label">{{ t('settings.confirmNewPassword') }}</td>
              <td class="col-value">
                <el-input v-model="passwordForm.confirmPassword" type="password" :placeholder="t('settings.pleaseConfirmNewPassword')" show-password />
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 管理网络配置表格 -->
    <div class="settings-card-item">
      <div class="section-header">
        <h3 class="section-title">{{ t('settings.ipConfig') }}</h3>
        <div class="action-buttons">
          <el-button class="save-btn" @click="saveIpConfig">{{ t('settings.saveConfig') }}</el-button>
        </div>
      </div>
      <div class="table-container">
        <table class="settings-table">
          <tbody>
            <tr>
              <td class="col-label">{{ t('settings.mode') }}</td>
              <td class="col-value" colspan="3">
                <el-radio-group v-model="ipConfig.mode">
                  <el-radio value="dhcp">{{ t('settings.dhcp') }}</el-radio>
                  <el-radio value="static">{{ t('settings.static') }}</el-radio>
                </el-radio-group>
              </td>
            </tr>
            <template v-if="ipConfig.mode === 'static'">
              <tr>
                <td class="col-label">{{ t('settings.website') }}</td>
                <td class="col-value">
                  <el-input v-model="ipConfig.ipAddress" :placeholder="t('settings.pleaseEnterWebsite')" />
                </td>
                <td class="col-label">{{ t('settings.subnetMask') }}</td>
                <td class="col-value">
                  <el-input v-model="ipConfig.subnetMask" :placeholder="t('settings.pleaseEnterSubnetMask')" />
                </td>
              </tr>
              <tr>
                <td class="col-label">{{ t('settings.gateway') }}</td>
                <td class="col-value">
                  <el-input v-model="ipConfig.gateway" :placeholder="t('settings.pleaseEnterGateway')" />
                </td>
                <td class="col-label">{{ t('settings.dns') }}</td>
                <td class="col-value">
                  <el-input v-model="ipConfig.dns" :placeholder="t('settings.pleaseEnterDns')" />
                </td>
              </tr>
            </template>
          </tbody>
        </table>
      </div>
    </div>

    <!-- PVE配置表格 -->
    <div class="settings-card-item">
      <div class="section-header">
        <h3 class="section-title">{{ t('settings.pveConfig') }}</h3>
        <div class="action-buttons">
          <el-button class="save-btn" @click="saveConfig">{{ t('settings.saveConfig') }}</el-button>
        </div>
      </div>
      <div class="table-container">
        <table class="settings-table">
          <tbody>
            <tr>
              <td class="col-label">{{ t('settings.ip') }}</td>
              <td class="col-value">
                <el-input v-model="pveConfig.host" :placeholder="t('settings.pleaseEnterIp')" />
              </td>
              <td class="col-label">{{ t('settings.port') }}</td>
              <td class="col-value">
                <el-input v-model="pveConfig.port" :placeholder="t('settings.pleaseEnterPort')" />
              </td>
            </tr>
            <tr>
              <td class="col-label">{{ t('settings.user') }}</td>
              <td class="col-value">
                <el-input v-model="pveConfig.user" :placeholder="t('settings.pleaseEnterUsername')" />
              </td>
              <td class="col-label">{{ t('settings.password') }}</td>
              <td class="col-value">
                <el-input v-model="pveConfig.password" type="password" :placeholder="t('settings.pleaseEnterPassword')" show-password />
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- FreeRDP配置表格 -->
    <div class="settings-card-item">
      <div class="section-header">
        <h3 class="section-title">{{ t('settings.freeRdpConfig') }}</h3>
        <div class="action-buttons">
          <el-button class="save-btn" @click="saveFreeRdpConfig">{{ t('settings.saveConfig') }}</el-button>
        </div>
      </div>
      <div class="table-container">
        <table class="settings-table freerdp-config-table">
          <tbody>
            <tr>
              <td class="col-label">{{ t('settings.rdpEncoder') }}</td>
              <td class="col-value freerdp-config-value" colspan="3">
                <el-radio-group v-model="freeRdpConfig.rdpEncoder">
                  <el-radio value="rfx">rfx</el-radio>
                  <el-radio value="gfx">gfx</el-radio>
                </el-radio-group>
              </td>
            </tr>
            <tr>
              <td class="col-label">{{ t('settings.gdiAcceleration') }}</td>
              <td class="col-value freerdp-config-value" colspan="3">
                <el-switch v-model="freeRdpConfig.gdiAcceleration" :active-text="t('settings.on')" :inactive-text="t('settings.off')" />
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 公网网关配置表格 -->
    <div class="settings-card-item">
      <div class="section-header">
        <h3 class="section-title">{{ t('settings.publicGatewayProxy') }}</h3>
        <div class="action-buttons">
          <el-button class="save-btn" @click="savePublicGatewayConfig">{{ t('settings.saveConfig') }}</el-button>
        </div>
      </div>
      <div class="table-container">
        <table class="settings-table">
          <tbody>
            <tr>
              <td class="col-label">{{ t('settings.ip') }}</td>
              <td class="col-value">
                <el-input v-model="publicGatewayConfig.ip" :placeholder="t('settings.pleaseEnterIp')" />
              </td>
              <td class="col-label">{{ t('settings.port') }}</td>
              <td class="col-value">
                <el-input v-model="publicGatewayConfig.port" :placeholder="t('settings.pleaseEnterPort')" />
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 内网网关配置表格 -->
    <div class="settings-card-item">
      <div class="section-header">
        <h3 class="section-title">{{ t('settings.internalGatewayProxy') }}</h3>
        <div class="action-buttons">
          <el-button class="save-btn" @click="saveInternalGatewayConfig">{{ t('settings.saveConfig') }}</el-button>
        </div>
      </div>
      <div class="table-container">
        <table class="settings-table">
          <tbody>
            <tr>
              <td class="col-label">{{ t('settings.ip') }}</td>
              <td class="col-value">
                <el-input v-model="internalGatewayConfig.ip" :placeholder="t('settings.pleaseEnterIp')" />
              </td>
              <td class="col-label">{{ t('settings.port') }}</td>
              <td class="col-value">
                <el-input v-model="internalGatewayConfig.port" :placeholder="t('settings.pleaseEnterPort')" />
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 系统配置表格 -->
    <div class="settings-card-item">
      <div class="section-header">
        <h3 class="section-title">{{ t('settings.systemConfig') }}</h3>
        <div class="action-buttons">
          <el-button class="save-btn" @click="saveConcurrencyLimit">{{ t('settings.saveConfig') }}</el-button>
        </div>
      </div>
      <div class="table-container">
        <table class="settings-table">
          <tbody>
            <tr>
              <td class="col-label">{{ t('settings.concurrencyLimit') }}</td>
              <td class="col-value" colspan="3">
                <el-input
                  v-model="concurrencyLimit"
                  :placeholder="t('settings.concurrencyLimitPlaceholder')"
                  maxlength="2"
                  inputmode="numeric"
                  @input="sanitizeConcurrencyLimit"
                />
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 产品信息表格 -->
    <div class="settings-card-item">
      <div class="section-header">
        <h3 class="section-title">{{ t('settings.productInfo') }}</h3>
        <div v-if="!licenseInfo.authorized" class="action-buttons">
          <el-button class="save-btn" @click="fetchRequestCode">{{ t('settings.applyCode') }}</el-button>
          <el-button class="save-btn" @click="openActivateDialog">{{ t('settings.activate') }}</el-button>
        </div>
      </div>
      <div class="table-container">
        <table class="settings-table product-info-table">
          <tbody>
            <tr>
              <td class="col-label">{{ t('settings.productName') }}</td>
              <td class="col-value product-info-value">{{ productInfo.product || '-' }}</td>
            </tr>
            <tr>
              <td class="col-label">{{ t('settings.version') }}</td>
              <td class="col-value product-info-value">{{ productInfo.version || '-' }}</td>
            </tr>
            <!-- 授权信息来自 /license/status -->
            <tr>
              <td class="col-label">{{ t('settings.license') }}</td>
              <td class="col-value product-info-value">{{ licenseInfo.authorized ? t('settings.professionalEdition') : t('settings.communityEdition') }}</td>
            </tr>
            <tr>
              <td class="col-label">{{ t('settings.licenseTo') }}</td>
              <td class="col-value product-info-value">{{ licenseInfo.authorized ? (licenseInfo.customer || '-') : '-' }}</td>
            </tr>
            <tr>
              <td class="col-label">{{ t('settings.licenseNo') }}</td>
              <td class="col-value product-info-value">{{ licenseInfo.authorized ? (licenseInfo.lid || '-') : '-' }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- 申请码对话框 -->
    <el-dialog
      v-model="applyCodeDialogVisible"
      :title="t('settings.applyCode')"
      width="min(480px, 80vw)"
      :close-on-click-modal="false"
      draggable
    >
      <div class="request-code-box">{{ requestCode }}</div>
      <template #footer>
        <div class="action-buttons dialog-footer">
          <el-button class="save-btn" @click="applyCodeDialogVisible = false">{{ t('settings.close') }}</el-button>
          <el-button class="save-btn" @click="copyRequestCode">{{ t('settings.copy') }}</el-button>
        </div>
      </template>
    </el-dialog>

    <!-- 激活授权对话框 -->
    <el-dialog
      v-model="activateDialogVisible"
      :title="t('settings.activate')"
      width="min(480px, 80vw)"
      :close-on-click-modal="false"
      draggable
    >
      <el-input
        v-model="activationKey"
        class="activation-key-input"
        type="textarea"
        :rows="4"
        :placeholder="t('settings.activationKeyPlaceholder')"
      />
      <template #footer>
        <div class="action-buttons dialog-footer">
          <el-button class="save-btn" @click="activateDialogVisible = false">{{ t('settings.close') }}</el-button>
          <el-button class="save-btn" :loading="activating" @click="activateLicense">{{ t('settings.activate') }}</el-button>
        </div>
      </template>
    </el-dialog>
    </div>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { ElMessage } from 'element-plus'
import axios from 'axios'

// 校验 IPv4 地址：四段数字，每段 0-255，不允许前导 0
const isValidIPv4 = (value) => {
  const parts = String(value || '').trim().split('.')
  if (parts.length !== 4) return false
  return parts.every(part => /^(0|[1-9]\d{0,2})$/.test(part) && Number(part) <= 255)
}

// 校验子网掩码：IPv4 格式且二进制为连续的 1 后接连续的 0（如 255.255.255.0）
const isValidSubnetMask = (value) => {
  const parts = String(value || '').trim().split('.')
  if (parts.length !== 4) return false
  if (!parts.every(part => /^\d{1,3}$/.test(part) && Number(part) <= 255)) return false
  const mask = parts.reduce((acc, part) => ((acc << 8) | Number(part)) >>> 0, 0)
  const inverted = (~mask) >>> 0
  return (inverted & (inverted + 1)) === 0
}

export default {
  name: 'Settings',
  setup() {
    const { t } = useI18n()
    
    const pveConfig = ref({
      host: '',
      port: '',
      user: '',
      password: ''
    })
    
    const passwordForm = ref({
      oldPassword: '',
      newPassword: '',
      confirmPassword: ''
    })
    
    const ipConfig = ref({
      mode: 'dhcp',
      ipAddress: '',
      subnetMask: '',
      gateway: '',
      dns: ''
    })
    
    const freeRdpConfig = ref({
      rdpEncoder: 'rfx',
      gdiAcceleration: false
    })
    
    const publicGatewayConfig = ref({
      ip: '',
      port: ''
    })
    
    const internalGatewayConfig = ref({
      ip: '',
      port: ''
    })
    
    const concurrencyLimit = ref('')
    
    const productInfo = ref({
      version: '',
      license: '',
      product: ''
    })

    const licenseInfo = ref({
      authorized: false,
      customer: '',
      lid: ''
    })

    const applyCodeDialogVisible = ref(false)
    const requestCode = ref('')
    const activateDialogVisible = ref(false)
    const activationKey = ref('')
    const activating = ref(false)

    const openActivateDialog = () => {
      activationKey.value = ''
      activateDialogVisible.value = true
    }

    const activateLicense = async () => {
      // 强制转为字符串并去除空白字符，避免非字符串内容被提交
      const key = String(activationKey.value == null ? '' : activationKey.value).replace(/\s+/g, '')

      if (!key) {
        ElMessage.warning(t('settings.pleaseEnterActivationKey'))
        return
      }
      if (activating.value) return

      activating.value = true
      try {
        const response = await axios.post('/license/activate', { key })
        const result = response.data

        activateDialogVisible.value = false
        if (result && result.data && result.data.authorized === true) {
          ElMessage.success(t('settings.activateSuccess'))
          // 稍作延迟，保证提示可见后再刷新
          setTimeout(() => window.location.reload(), 800)
        } else {
          ElMessage.error(t('settings.invalidLicense'))
        }
      } catch (error) {
        console.error('激活失败:', error)
        activateDialogVisible.value = false
        ElMessage.error(t('settings.activateFailed') + ': ' + error.message)
      } finally {
        activating.value = false
      }
    }

    const fetchRequestCode = async () => {
      try {
        const response = await axios.get('/license/request-code')
        const result = response.data

        if (result.code === 0 && result.data && result.data.requestCode) {
          requestCode.value = result.data.requestCode
          applyCodeDialogVisible.value = true
        } else {
          ElMessage.error(result.message || t('settings.getRequestCodeFailed'))
        }
      } catch (error) {
        console.error('获取申请码失败:', error)
        ElMessage.error(t('settings.getRequestCodeFailed') + ': ' + error.message)
      }
    }

    const copyRequestCode = async () => {
      try {
        if (navigator.clipboard && window.isSecureContext) {
          await navigator.clipboard.writeText(requestCode.value)
        } else {
          const textarea = document.createElement('textarea')
          textarea.value = requestCode.value
          textarea.style.position = 'fixed'
          textarea.style.left = '-9999px'
          document.body.appendChild(textarea)
          textarea.select()
          document.execCommand('copy')
          document.body.removeChild(textarea)
        }
        ElMessage.success(t('settings.copySuccess'))
      } catch (error) {
        console.error('复制申请码失败:', error)
        ElMessage.error(t('settings.copyFailed'))
      }
    }

    const fetchLicenseStatus = async () => {
      try {
        const response = await axios.get('/license/status')
        const result = response.data

        if (result.code === 0 && result.data) {
          licenseInfo.value = result.data
        }
      } catch (error) {
        console.error('获取授权状态失败:', error)
      }
    }
    
    const fetchPveConfig = async () => {
      try {
        const response = await axios.get('/setting/pve')
        const result = response.data
        
        if (result.data) {
          pveConfig.value.host = result.data.host || ''
          pveConfig.value.port = result.data.port || ''
          pveConfig.value.user = result.data.user || ''
        }
      } catch (error) {
        console.error('获取PVE配置失败:', error)
      }
    }
    
    const fetchIpConfig = async () => {
      try {
        const response = await axios.get('/setting/ipmode')
        const result = response.data
        
        if (result.data) {
          ipConfig.value.mode = result.data.ip_mode || 'dhcp'
          if (result.data.ip_mode === 'static') {
            ipConfig.value.ipAddress = result.data.ip_address || ''
            ipConfig.value.subnetMask = result.data.ip_netmask || ''
            ipConfig.value.gateway = result.data.ip_gateway || ''
            ipConfig.value.dns = result.data.ip_dns || ''
          }
        }
      } catch (error) {
        console.error('获取网络配置失败:', error)
      }
    }
    
    const fetchPublicGatewayConfig = async () => {
      try {
        const response = await axios.get('/setting/publicgateway')
        const result = response.data
        
        if (result.data) {
          publicGatewayConfig.value.ip = result.data.gwPublicHost || ''
          publicGatewayConfig.value.port = result.data.gwPublicPort || ''
        }
      } catch (error) {
        console.error('获取公网网关代理配置失败:', error)
      }
    }
    
    const fetchInternalGatewayConfig = async () => {
      try {
        const response = await axios.get('/setting/gateway')
        const result = response.data
        
        if (result.data) {
          internalGatewayConfig.value.ip = result.data.gwHost || ''
          internalGatewayConfig.value.port = result.data.gwPort || ''
        }
      } catch (error) {
        console.error('获取内网网关代理配置失败:', error)
      }
    }
    
    const fetchFreeRdpConfig = async () => {
      try {
        const response = await axios.get('/setting/rdpconf')
        const result = response.data
        
        if (result.data) {
          freeRdpConfig.value.rdpEncoder = result.data.rdpCoder || 'rfx'
          freeRdpConfig.value.gdiAcceleration = result.data.rdpGdi === '1'
        }
      } catch (error) {
        console.error('获取FreeRDP配置失败:', error)
      }
    }
    
    const saveConfig = async () => {
      try {
        const response = await axios.post('/setting/pve', {
          host: pveConfig.value.host,
          port: pveConfig.value.port,
          user: pveConfig.value.user,
          password: pveConfig.value.password
        })
        const result = response.data
        
        if (result.code === 200) {
          ElMessage.success(t('settings.pveConfigSaveSuccess'))
          // console.log('保存的配置:', pveConfig.value)
        } else {
          ElMessage.error(result.message || t('settings.saveFailed'))
        }
      } catch (error) {
        console.error('保存PVE配置失败:', error)
        ElMessage.error(t('settings.saveFailed'))
      }
    }
    
    const changePassword = async () => {
      if (!passwordForm.value.oldPassword) {
        ElMessage.warning(t('settings.pleaseEnterOldPasswordFirst'))
        return
      }
      if (!passwordForm.value.newPassword) {
        ElMessage.warning(t('settings.pleaseEnterNewPasswordFirst'))
        return
      }
      if (passwordForm.value.newPassword.length < 6) {
        ElMessage.error(t('settings.passwordLengthError'))
        return
      }
      if (!passwordForm.value.confirmPassword) {
        ElMessage.warning(t('settings.pleaseConfirmNewPasswordFirst'))
        return
      }
      if (passwordForm.value.newPassword !== passwordForm.value.confirmPassword) {
        ElMessage.error(t('settings.passwordsNotMatch'))
        return
      }
      
      try {
        const response = await axios.post('/setting/updateadminpassword', {
          oldPassword: passwordForm.value.oldPassword,
          newPassword: passwordForm.value.newPassword
        })
        const result = response.data
        
        if (result.code === 200) {
          ElMessage.success(t('settings.passwordChangeSuccess'))
          // console.log('修改密码:', passwordForm.value)
          passwordForm.value = {
            oldPassword: '',
            newPassword: '',
            confirmPassword: ''
          }
        } else {
          ElMessage.error(result.message || t('settings.passwordUpdateFailed'))
        }
      } catch (error) {
        console.error('更新管理员密码失败:', error)
        ElMessage.error(t('settings.passwordUpdateFailed'))
      }
    }
    
    const saveIpConfig = async () => {
      try {
        let requestData
        if (ipConfig.value.mode === 'static') {
          const address = (ipConfig.value.ipAddress || '').trim()
          const netmask = (ipConfig.value.subnetMask || '').trim()
          const gateway = (ipConfig.value.gateway || '').trim()
          const dns = (ipConfig.value.dns || '').trim()

          if (!address) {
            ElMessage.warning(t('settings.ipAddressRequired'))
            return
          }
          if (!isValidIPv4(address)) {
            ElMessage.warning(t('settings.ipAddressInvalid'))
            return
          }
          if (!netmask) {
            ElMessage.warning(t('settings.subnetMaskRequired'))
            return
          }
          if (!isValidSubnetMask(netmask)) {
            ElMessage.warning(t('settings.subnetMaskInvalid'))
            return
          }
          if (!gateway) {
            ElMessage.warning(t('settings.gatewayRequired'))
            return
          }
          if (!isValidIPv4(gateway)) {
            ElMessage.warning(t('settings.gatewayInvalid'))
            return
          }
          if (!dns) {
            ElMessage.warning(t('settings.dnsRequired'))
            return
          }
          if (!isValidIPv4(dns)) {
            ElMessage.warning(t('settings.dnsInvalid'))
            return
          }

          requestData = {
            ip_mode: 'static',
            address,
            netmask,
            gateway,
            dns
          }
        } else {
          requestData = {
            ip_mode: 'dhcp'
          }
        }
        
        const response = await axios.post('/setting/ipmode', requestData)
        const result = response.data
        
        if (result.code === 200) {
          ElMessage.success(t('settings.ipConfigSaveSuccess'))
          // console.log('保存的IP配置:', requestData)
        } else {
          ElMessage.error(result.message || t('settings.saveFailed'))
        }
      } catch (error) {
        console.error('保存网络配置失败:', error)
        ElMessage.error(t('settings.saveFailed'))
      }
    }
    
    const saveFreeRdpConfig = async () => {
      try {
        const response = await axios.post('/setting/rdpconf', {
          rdpCoder: freeRdpConfig.value.rdpEncoder,
          rdpGdi: freeRdpConfig.value.gdiAcceleration ? '1' : '0'
        })
        const result = response.data
        
        if (result.code === 200) {
          ElMessage.success(t('settings.freeRdpConfigSaveSuccess'))
          // console.log('保存的FreeRDP配置:', freeRdpConfig.value)
        } else {
          ElMessage.error(result.message || t('settings.saveFailed'))
        }
      } catch (error) {
        console.error('保存FreeRDP配置失败:', error)
        ElMessage.error(t('settings.saveFailed'))
      }
    }
    
    const savePublicGatewayConfig = async () => {
      try {
        const response = await axios.post('/setting/publicgateway', {
          gwPublicHost: publicGatewayConfig.value.ip,
          gwPublicPort: publicGatewayConfig.value.port
        })
        const result = response.data
        
        if (result.code === 200) {
          ElMessage.success(t('settings.publicGatewaySaveSuccess'))
          // console.log('保存的公网网关代理配置:', publicGatewayConfig.value)
        } else {
          ElMessage.error(result.message || t('settings.saveFailed'))
        }
      } catch (error) {
        console.error('保存公网网关代理配置失败:', error)
        ElMessage.error(t('settings.saveFailed'))
      }
    }
    
    const saveInternalGatewayConfig = async () => {
      try {
        const response = await axios.post('/setting/gateway', {
          gwHost: internalGatewayConfig.value.ip,
          gwPort: internalGatewayConfig.value.port
        })
        const result = response.data
        
        if (result.code === 200) {
          ElMessage.success(t('settings.internalGatewaySaveSuccess'))
          // console.log('保存的内网网关代理配置:', internalGatewayConfig.value)
        } else {
          ElMessage.error(result.message || t('settings.saveFailed'))
        }
      } catch (error) {
        console.error('保存内网网关代理配置失败:', error)
        ElMessage.error(t('settings.saveFailed'))
      }
    }
    
    const fetchConcurrencyLimit = async () => {
      try {
        const response = await axios.get('/setting/concurrencylimit')
        const result = response.data
        
        if (result.data) {
          concurrencyLimit.value = String(result.data.concurrencyLimit == null ? '' : result.data.concurrencyLimit)
        }
      } catch (error) {
        console.error('获取并发任务限制失败:', error)
      }
    }
    
    // 输入过滤：只保留数字，最多两位
    const sanitizeConcurrencyLimit = (value) => {
      concurrencyLimit.value = String(value == null ? '' : value).replace(/\D/g, '').slice(0, 2)
    }
    
    const saveConcurrencyLimit = async () => {
      const value = String(concurrencyLimit.value == null ? '' : concurrencyLimit.value).trim()
      if (!/^\d+$/.test(value) || Number(value) < 1 || Number(value) > 50) {
        ElMessage.warning(t('settings.concurrencyLimitInvalid'))
        return
      }
      
      try {
        const response = await axios.post('/setting/concurrencylimit', {
          concurrencyLimit: String(Number(value))
        })
        const result = response.data
        
        if (result.code === 200) {
          ElMessage.success(t('settings.concurrencyLimitSaveSuccess'))
        } else {
          ElMessage.error(result.message || t('settings.saveFailed'))
        }
      } catch (error) {
        console.error('保存并发任务限制失败:', error)
        ElMessage.error(t('settings.saveFailed'))
      }
    }
    
    const fetchProductInfo = async () => {
      try {
        const response = await axios.get('/setting/productVersion')
        const result = response.data
        
        if (result.code === 200 && result.data) {
          productInfo.value = result.data
        }
      } catch (error) {
        console.error('获取产品信息失败:', error)
      }
    }
    
    onMounted(() => {
      fetchPveConfig()
      fetchIpConfig()
      fetchPublicGatewayConfig()
      fetchInternalGatewayConfig()
      fetchConcurrencyLimit()
      fetchFreeRdpConfig()
      fetchProductInfo()
      fetchLicenseStatus()
    })
    
    return {
      t,
      pveConfig,
      passwordForm,
      ipConfig,
      freeRdpConfig,
      publicGatewayConfig,
      internalGatewayConfig,
      concurrencyLimit,
      productInfo,
      licenseInfo,
      applyCodeDialogVisible,
      requestCode,
      activateDialogVisible,
      activationKey,
      activating,
      openActivateDialog,
      activateLicense,
      fetchRequestCode,
      copyRequestCode,
      saveConfig,
      changePassword,
      saveIpConfig,
      saveFreeRdpConfig,
      savePublicGatewayConfig,
      saveInternalGatewayConfig,
      sanitizeConcurrencyLimit,
      saveConcurrencyLimit
    }
  }
}
</script>

<style scoped>
.settings-container {
  background: #f8f7fc;
  padding: 16px 20px 20px 20px;
  width: 100%;
  min-height: 100%;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  --fs-base: 15px;
  --fs-header: 15px;
  --fs-card-title: clamp(18px, 1.3vw, 26px);
}

.settings-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  align-items: stretch;
}

.settings-page-title {
  font-size: 20px;
  font-weight: 600;
  color: #5c6bc0;
  margin: 0 0 8px 0;
  line-height: 1.2;
}

.settings-card-item {
  background: #fcfcfd;
  border: 1px solid rgba(92, 107, 192, 0.25);
  border-radius: 4px;
  margin-bottom: 0;
  display: flex;
  flex-direction: column;
  padding: 16px 20px 20px 20px;
  box-sizing: border-box;
}

.settings-card-item > .section-title {
  margin-bottom: 12px;
}

.section-title {
  font-size: 17px;
  font-weight: 600;
  color: #5c6bc0;
  margin: 0;
  padding: 0;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
  flex-shrink: 0;
}

.table-container {
  width: 100%;
  overflow: hidden;
  border-radius: 4px;
  flex: 1;
}

.settings-table {
  width: 100%;
  border-collapse: collapse;
  border: 1px solid rgba(92, 107, 192, 0.25);
  background: #fcfcfd;
  font-size: var(--fs-base);
}

.settings-table td {
  padding: 0 clamp(12px, 1vw, 18px);
  border: 1px solid rgba(92, 107, 192, 0.25);
  vertical-align: middle;
  text-align: center;
  height: 48px;
  box-sizing: border-box;
}

.col-label {
  background-color: rgba(92, 107, 192, 0.06);
  font-weight: 600;
  color: #909399;
  font-size: var(--fs-header);
  width: clamp(90px, 8vw, 140px);
  min-width: clamp(90px, 8vw, 140px);
}

.col-value {
  width: auto;
  min-width: 0;
}

.col-value :deep(.el-input) {
  width: 100%;
  height: 100%;
}

.col-value :deep(.el-input__wrapper) {
  width: 100%;
  box-shadow: none;
  border-radius: 0;
  padding: 0 clamp(12px, 1vw, 18px);
  min-height: unset;
  height: 100%;
  background-color: transparent;
}

.col-value :deep(.el-input__inner) {
  width: 100%;
  height: 100%;
  font-size: var(--fs-base);
}

.col-value :deep(.el-select) {
  width: 100%;
  height: 100%;
}

.col-value :deep(.el-select .el-input__wrapper) {
  width: 100%;
  box-shadow: none;
  border-radius: 0;
  padding: 0 clamp(12px, 1vw, 18px);
  min-height: unset;
  height: 100%;
}

.col-value :deep(.el-select__selected-item) {
  font-size: var(--fs-base);
  text-align: center;
  justify-content: center;
  width: 100%;
}

.col-value :deep(.el-radio-group) {
  padding: 0;
  min-height: unset;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  font-size: var(--fs-base);
}

.col-value :deep(.el-radio) {
  font-size: var(--fs-base);
}

.col-value :deep(.el-radio__label) {
  font-size: inherit;
}

.col-value :deep(.el-switch) {
  font-size: var(--fs-base);
}

.col-value :deep(.el-switch__label) {
  font-size: inherit;
}

.action-buttons {
  display: flex;
  gap: 10px;
}

.action-buttons :deep(.el-button) {
  font-size: var(--fs-base);
}

.action-buttons :deep(.save-btn) {
  background-color: rgba(92, 107, 192, 0.12);
  border-color: rgba(92, 107, 192, 0.4);
  color: #5c6bc0;
  font-size: var(--fs-base);
  transition: all 0.2s;
}

.action-buttons :deep(.save-btn:hover) {
  background-color: #5c6bc0;
  border-color: #5c6bc0;
  color: #fff;
}

.action-buttons :deep(.save-btn:active) {
  background-color: #3949ab;
  border-color: #3949ab;
  color: #fff;
}

.dialog-footer {
  justify-content: flex-end;
}

.request-code-box {
  width: 100%;
  padding: 10px 14px;
  border: 1px solid rgba(92, 107, 192, 0.25);
  border-radius: 4px;
  background: #f8f8fb;
  font-family: Consolas, Monaco, monospace;
  font-size: var(--fs-base);
  color: #333;
  line-height: 1.6;
  word-break: break-all;
  user-select: text;
  box-sizing: border-box;
}

.activation-key-input :deep(.el-textarea__inner) {
  font-family: Consolas, Monaco, monospace;
  font-size: var(--fs-base);
  line-height: 1.6;
  word-break: break-all;
}

.product-info-table .product-info-value {
  font-size: var(--fs-base);
  text-align: left;
  /* 与其他列中 el-input__wrapper 的内边距一致，保证文本起点对齐 */
  padding-left: calc(clamp(12px, 1vw, 18px) * 2);
}

.freerdp-config-table .freerdp-config-value :deep(.el-radio-group) {
  padding: 0;
  min-height: unset;
  height: 100%;
}

@media (max-width: 768px) {
  .settings-container {
    padding: 10px;
    --fs-card-title: 16px;
  }

  .settings-grid {
    grid-template-columns: 1fr;
    gap: 10px;
  }
}

@media (max-width: 480px) {
  .settings-container {
    --fs-card-title: 15px;
  }
}
</style>
