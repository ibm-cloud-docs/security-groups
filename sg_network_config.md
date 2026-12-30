---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-30"

keywords: configuration, network, virtual server, instance, security

subcollection: security-groups


---

{{site.data.keyword.attribute-definition-list}}

# Configuring security groups with existing {{site.data.keyword.cloud_notm}} network settings
{: #existing-network-configurations-and-security-groups}

Learn how {{site.data.keyword.cloud}} security groups augment existing network configurations. A security group cannot span across networks that cannot communicate with one another.
{: shortdesc}

Security groups are interface constructs, they're not IP-specific. When a virtual server has a public interface with a security group applied, the security group also applies to the interfaces assigned to the portable subnet.

To prevent DHCP spoofing, a `DROP` rule is added as a mandate whenever the security group is applied. As such, trying to set a DHCP server by using a secondary portable subnet doesn't work with a security group applied.

If virtual server instances cannot communicate with one another, adding them to a security group does not change that behavior. Gateways must allow the traffic that is defined by the selected security groups.

If your account is enabled for custom private addressing (CPA) and security groups, be aware that security groups are scoped to the account level but not the network level. Security groups are defined by IP addresses, not private networks.

Security groups are available in all data centers with virtual server instance provisioning.
