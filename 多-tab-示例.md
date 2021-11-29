```

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs
defaultValue="k3s"
values={[
{ label: 'K3s', value: 'k3s', },
{ label: 'RKE', value: 'rke', },
{ label: 'Docker', value: 'docker', },
{ label: 'RancherD', value: 'RancherD', },
]}>

<TabItem value="k3s">

text

<figcaption> Rancher Server 节点的入站规则</figcaption>

| 协议 | 端口  | 源                       | 描述               |
| ---- | ----- | ------------------------ | ------------------ |
| TCP  | 6443  | K3s server 节点          | Kubernetes API     |
| UDP  | 8472  | K3s server 和 agent 节点 | Flannel VXLAN 需要 |
| TCP  | 10250 | K3s server 和 agent 节点 | kubelet            |

通常情况下，可以允许全部出站流量。

</TabItem>

<TabItem value="rke">

text                             |

</TabItem>

<TabItem value="RancherD">

text

</TabItem>

<TabItem value="docker">

text

</TabItem>

</Tabs>

```

效果：

![](https://tva1.sinaimg.cn/large/008i3skNgy1gwwad0d0utj31700a6ab2.jpg)