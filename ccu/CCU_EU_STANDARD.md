# CCU欧标充电桩法规标准与保护机制

本文档梳理 ccu 中实现的欧标充电桩充电法规标准及相关保护检测功能。

---

## 1. 标准依据

| 标准号 | 说明 |
|--------|------|
| **IEC 61851-1** | EVSE通用要求（充电桩） |


---

## 2. 充电枪状态机

代码实现了OCPP标准定义的充电枪状态机，状态转换如下：

![充电枪状态机](https://minimax-algeng-chat-tts.oss-cn-wulanchabu.aliyuncs.com/ccv2%2F2026-05-13%2FMiniMax-M2.7%2F2051680832145330194%2F94593241c338e57174da1155ea12717353481b051fa529ce5614e8df27c94c1b..png?Expires=1778692162&OSSAccessKeyId=LTAI5tGLnRTkBjLuYPjNcKQ8&Signature=oz3GnSbHoMConCHgV9YYpVUFN0A%3D)



### 状态说明

| 状态 | 说明 |
|------|------|
| **AVAILABLE** | 可用 - 枪空闲，可接受充电请求 |
| **PREPARING** | 准备 - 车辆已连接，身份验证中或等待启动 |
| **CHARGING** | 充电中 - 正在充电 |
| **SUSPENDED_EVSE** | 暂停(EVSE侧) - 充电桩暂停供电 |
| **SUSPENDED_EV** | 暂停(EV侧) - 车辆暂停充电 |
| **FINISHING** | 结束中 - 充电完成，正在结算 |
| **RESERVE** | 预约占用 - 被预约锁定 |
| **UNAVAILABLE** | 不可用 - 维护中或被禁用 |
| **FAULTED** | 故障 - 发生错误需排除 |

### 状态转换条件

| 当前状态 | 事件 | 下一状态 | 说明 |
|---------|------|---------|------|
| AVAILABLE | 插枪+授权 | PREPARING | 车辆插枪并完成身份验证 |
| AVAILABLE | 预约开始 | RESERVE | 预约时间到达 |
| RESERVE | 授权启动 | PREPARING | 用户到场开始充电 |
| RESERVE | 预约取消/超时 | AVAILABLE | 预约失效 |
| PREPARING | 车辆准备就绪 | CHARGING | 车端准备好，开始供电 |
| PREPARING | 拔枪/超时 | AVAILABLE | 车辆断开或超时 |
| CHARGING | 充电完成 | FINISHING | 达到SOC目标或时间 |
| CHARGING | 用户停止 | FINISHING | 用户主动停止 |
| CHARGING | EVSE暂停 | SUSPENDED_EVSE | 桩侧故障需暂停 |
| CHARGING | EV暂停 | SUSPENDED_EV | 车侧请求暂停 |
| CHARGING | 拔枪 | FAULTED | 充电中意外拔枪 |
| SUSPENDED_EVSE | 恢复 | CHARGING | 故障消除恢复 |
| SUSPENDED_EV | 恢复 | CHARGING | 车端恢复充电 |
| SUSPENDED_EVSE | 故障 | FAULTED | 严重故障 |
| SUSPENDED_EV | 拔枪 | FAULTED | 暂停中拔枪 |
| FINISHING | 完成 | AVAILABLE | 结算完成 |
| *任意* | 严重故障 | FAULTED | 紧急故障直接跳转 |

---

## 3. CP (Control Pilot) 电压阈值

符合 IEC 61851-1 规定的CP信号电压检测

| 标称电压 | 说明 |
|---------|------|
| **12V** | 车辆未连接/可用状态 |
| **9V** | 车辆已连接/准备状态 |
| **6V** | 车辆准备充电/充电中(无冷却) |
| **3V** | 车辆充电中(需冷却) |
| **0V** | 错误状态 |
| **-12V** | 车辆二极管电路异常 |

### 二极管检测要求

IEC 61851-1 要求车辆端CP电路必须包含二极管，用于检测车辆是否连接。

---

## 4. PP (Proximity Pilot) 电缆电流限制检测

符合 IEC 61851-1 的电缆容量识别机制

| 电缆规格 | PP电阻值 | 说明 |
|---------|---------|------|
| **13A** | 1500Ω | 低功率慢充 |
| **16A** | 680Ω | 中功率慢充 |
| **32A** | 220Ω | 高功率慢充 |
| **63A** | 100Ω | 快充 |
| **70A** | 100Ω | 快充 |
| **断开** | 4500Ω | 电缆未连接 |
| **异常** | 超出范围 | 电缆识别错误 |

---

## 5. 充电策略（三相切换）

支持多种三相供电组合

| 策略 | 说明 |
|------|------|
| **L1L2** | L1+L2两相 |
| **L3L1** | L3+L1两相 |
| **L2L3** | L2+L3两相 |
| **NL1** | N+L1单相 |
| **NL2** | N+L2单相 |
| **NL3** | N+L3单相 |
| **NL1L2L3** | N+L1+L2+L3三相 |

---

## 6. 枪类型支持

支持 AC 和 DC 快充多种模式

| 枪类型 | 说明 |
|--------|------|
| **AC** | AC交流充电 |
| **CCS** | Combo CCS直流快充 |
| **CHAdeMO** | 日规CHAdeMO直流快充 |

---

## 7. 故障代码枚举

| 错误码 | 说明 |
|-------|------|
| EVSE_STATUS_NORMAL | 正常 |
| UT_FAULT | 桩体欠压故障 |
| GTC_FAULT | 桩体接地故障(Ground Test Contact) |
| BOD_FAULT | 桩体欠压断电(Brown-out Detection) |
| PEN_FAULT | 桩体PEN线故障 |
| OVER_TEMP_FAULT | 桩体过温故障 |
| OVER_HUMI_FAULT | 桩体潮湿故障 |
| RFID_COM_FAULT | RFID通信故障 |
| GUN_CONTACTOR1_FAULT | 枪接触器1故障 |
| GUN_CONTACTOR2_FAULT | 枪接触器2故障 |
| GUN_RCD_TRIP_FAULT | 枪漏电跳闸 |
| GUN_OVER_VOLTAGE_FAULT | 枪过压故障 |
| GUN_UNDER_VOLTAGE_FAULT | 枪欠压故障 |
| GUN_OVER_CURRENT_FAULT | 枪过流故障(立即停机) |
| GUN_LOCK_FB_FAULT | 枪锁反馈故障 |
| GUN_METER_COM_FAULT | 枪电表通信故障 |
| GUN_ENERGY_CALCULATE_FAULT | 枪计量故障 |
| GUN_PP_ERROR | PP电缆匹配错误 |
| CAR_DIODE_FAULT | 车辆二极管故障 |
| EARTH_SYSTEM_ERROR | 接地系统错误 |
| GUN_LOW_CURRENT_FAULT | 枪低电流故障(立即停机) |
| CP_LINK_ABN | CP链路异常 |
| PLUG_OUT | 拔枪 |
| CAR_READY_TIMEOUT | 车辆准备超时 |
| E_END_BY_USER | 用户主动停止 |
| CHARGING_STRATEGY_ERROR | 充电策略错误 |

---

## 8. 保护检测详解

### 8.1 保护功能分类

#### 枪级电气保护

| 保护项 | 说明 |
|--------|------|
| 电表通信故障 | Meter UART通信失败 |
| 漏电跳闸 | RCD保护动作 |
| 接触器1故障 | 主接触器反馈异常 |
| 接触器2故障 | 副接触器反馈异常 |
| 枪锁反馈故障 | 电子锁未锁定 |
| 计量通信故障 | 计费芯片通信异常 |
| 过压保护 | 输出电压超限 |
| 欠压保护 | 输出电压低限 |
| 过流保护 | 输出电流超限 |
| 欠流保护 | 输出电流异常低 |
| PP电缆故障 | 电缆容量不匹配 |

#### 系统级保护

| 保护项 | 说明 |
|--------|------|
| 温度过高 | EVSE过温 |
| 湿度过高 | 环境湿度超标 |
| PEN故障 | 接地/PEN线检测异常 |
| PE电流故障 | 接地电流异常 |
| UT故障 | 欠压脱扣(Under Voltage Trip) |
| GTC故障 | 接地连续性测试失败(Ground Test Contact) |
| BOD故障 | 欠压断电(Brown-out Detection) |
| 枪座锁故障 | 锁止机构异常 |
| 电表故障 | 电能表故障 |
| RFID通信故障 | RFID模块通信异常 |

### 8.2 实时异常状态跟踪

用于记录故障发生时刻，便于故障分析和诊断：
- 低电流异常记录
- 过流异常记录
- 过压异常记录
- 欠压异常记录

---

## 9. 故障处理流程

### 9.1 进入故障条件

1. 检测到任何保护触发
2. 设置错误码
3. 停止充电
4. 更新状态为FAULTED

### 9.2 故障恢复条件

以下故障需要用户介入才能恢复：
- GTC_FAULT - 接地故障
- PEN_FAULT - PEN线故障
- GUN_LOW_CURRENT_FAULT - 低电流
- GUN_RCD_TRIP_FAULT - 漏电跳闸
- GUN_OVER_CURRENT_FAULT - 过流
- GUN_PP_ERROR - PP电缆错误
- CAR_DIODE_FAULT - 车辆二极管故障
- CP_LINK_ABN - CP链路异常

其他故障在车辆断开后可自动恢复。

---

