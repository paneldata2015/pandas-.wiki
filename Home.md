Welcome to the pandas- wiki!
比较两段代码的差异：
*  `**for i in data_14.index**:`
*       `if data_14.loc[i, 'stkcd'] in list(eosp_14.loc[:, 'stkcd']):`
*           `data_14.loc[i, 'treat'] = 1`
*      `else:`
*           `data_14.loc[i, 'treat'] = 0`
# # # # # # # # # # # # # # # # # # # # # # 
* `**for i in range(len(data_14.loc[:, 'stkcd'])**:`
*     `if data_14.loc[i, 'stkcd'] in list(eosp_14.loc[:, 'stkcd']):`
*         `data_14.loc[i, 'treat'] = 1`
*     `else:`
*         `data_14.loc[i, 'treat'] = 0`
两段代码都希望对data中的某一列循环，但是不同之处在于，index与range(len(index))并不相同，若原数据包含[0,1, 2, 3...,10],但是其索引值并不一定与[0, 1, 2, 3, ..., 10]一一对应，因此结果完全不同。
