# aop相关:
1、注意通过afterPropertiesSet 再次获取的bean 无法被aop，原因待查，可能跟加载机制有关系。
if (beanFactory.containsBean("subSitePluginService")) {
subSitePluginService = (SubSitePluginService) beanFactory.getBean("subSitePluginService");
}

2、xml配置
aop:config、aop:aspect、aop:pointcut 见网络