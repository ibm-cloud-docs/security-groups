---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-30"

keywords: create, new, rule, ssh, icmp

subcollection: security-groups

---

{{site.data.keyword.attribute-definition-list}}

# Creating security group rules in {{site.data.keyword.cloud_notm}}
{: #creating-a-new-rule}

Learn how to allow incoming requests (SSH and ICMP) and their related (outgoing) traffic flows for your {{site.data.keyword.cloud}} security groups by creating rules.
{: shortdesc}

1. From the [IBM Cloud console](https://cloud.ibm.com/), click the Menu icon ![Menu icon](../../icons/icon_hamburger.svg) > **Classic Infrastructure** to get to the Classic Infrastructure landing page.
1. From the Classic Infrastructure menu, select **Security** >  **Network Security** > **Security Groups** to get to the Security Groups page.
1. On the Security Groups page, select the security group object to which you want to add a rule.
1. On the Rules tab, click the **Create rule +** button.
1. Specify the rule's Direction, IP Type, Protocol, Port Range, Type, Code, and Source when applicable (based on the Protocol selection).

   Unless you use another Security Group as the source, leave **Source Type** as **CIDR Block**.
   {: note}

   The figure shows **All ICMP** selected as the protocol, which means all ICMP types and codes are allowed. Additionally, the Source field is being left empty, by using the default value of `0.0.0.0/0`, the equivalent to any IP address or subnet.

1. Click **OK** to finish.

## Next steps
{: #next-step-3}

[Assign instances to the security group](/docs/security-groups?topic=security-groups-assigning-instances-to-the-security-group) using either the Security menu or the Device menu.
