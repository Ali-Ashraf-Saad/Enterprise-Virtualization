# مشروع Enterprise Virtualization باستخدام VMware ESXi

## نبذة عن المشروع

تم إنشاء وإدارة بيئة افتراضية صغيرة باستخدام **VMware ESXi**، تشمل:

* Server VM وClient VM
* شبكة افتراضية مشتركة وPortgroup
* اختبار الاتصال بين الـVMs
* تشغيل Web Server والوصول إليه من الـClient
* إنشاء Snapshot
* إدارة Users وPermissions
* مراقبة CPU وMemory وDatastore
* إدارة ESXi عبر Direct Console وHost Client وSSH

---

## بيئة المشروع

```text
Physical Laptop
      │
    QEMU/KVM
      │
    VMware ESXi
      │
 ┌────┴─────┐
 │          │
Server VM  Client VM
```

الشبكة:

```text
VMs
 │
VM Network
 │
vSwitch0
 │
vmnic0
 │
Network
```

---

## توثيق الخطوات

| #  | الصورة                            | ما تم تنفيذه                                           |
| -- | --------------------------------- | ------------------------------------------------------ |
| 01 | `01_VM_Network_Portgroup.png`     | إعداد الـPortgroup والشبكة                             |
| 02 | `02_VMs_Ping.png`                 | اختبار الاتصال بين الـVMs                              |
| 03 | `03_Web_Server_Client_Access.png` | تشغيل Web Server والوصول إليه من الـClient             |
| 04 | `04_Snapshot.png`                 | إنشاء Snapshot للـServer VM                            |
| 05 | `05_Set_Server_VM_Permission.png` | إعطاء `ali-server-view` صلاحية Read-only على Server VM |
| 06 | `06_Server_VM_Permission.png`     | التحقق من صلاحية المستخدم                              |
| 07 | `07_Set_Host_Permission.png`      | إعطاء `ali-host-view` صلاحية Read-only على الـHost     |
| 08 | `08_Host_Permission.png`          | التحقق من صلاحية الـHost                               |
| 09 | `09_Datastore.png`                | فحص استخدام الـDatastore                               |
| 10 | `10_CPU_Memory.png`               | فحص CPU وMemory                                        |
| 11 | `11_Direct_Console.png`           | اختبار الشبكة من Direct Console                        |
| 12 | `12_Host_Client.png`              | الدخول إلى ESXi Host Client                            |
| 13 | `13_SSH_esxcli.png`               | استخدام SSH وأوامر `esxcli`                            |

---

## النتيجة

تم تنفيذ جميع المكونات الأساسية المطلوبة في المشروع:

```text
VM Deployment
      +
Networking
      +
Server Application
      +
Client Access
      +
Snapshot
      +
Permissions
      +
Resource Monitoring
      +
Host Management
```