使用说明：function为按钮绑定处理的方法，bindId为父级元素id

	1、加载框：
	yDialog.loadingDlg('bindId', '正在加载中，请稍后...' [, cssData]);
	2、确定框：
	yDialog.okDlg('bindId', '加载失败，请重试！' [, function () { }] [, cssData]);
	3、确定取消框：
	yDialog.okCancelDlg('bindId', '加载失败，请重试！' [, function () { }] [, function () { }] [, cssData]);
	4、删除取消框：
	yDialog.deleteCancelDlg('bindId', '确认删除吗？', function () { } [, function () { }] [, cssData]);
	5、隐藏：
	yDialog.hide([speed]);
	6、警告框：
	yDialog.warnDlg('bindId', '加载失败，请重试！' [, function () { }] [, cssData]);
	7、通用弹框：
	yDialog.dialog({...});

	实例1（以删除取消框为例）：
			yDialog.deleteCancelDlg('bindDiv', '确认删除吗？', function () {
					alert("删除");
					yDialog.loadingDlg('bindDiv', '正在加载中，请稍后...');
					setTimeout(function () {
						yDialog.hide();
					}, 2000);
				}, function () {
					alert("取消");
					yDialog.hide();
				}, [{
					shadow: { 'background-color': 'rgba(0,0,0,0.4)', 'position': 'fixed' },
					box: { 'box-shadow': '0 0 0 #ccc' }
				}]);

	实例2（通用弹框）：
			yDialog.dialog({
					bindId: "bodyDiv",			//绑定的父级元素Id
					isLoadingDlg: false,		//是否为加载框，如果不填，默认为false【可选】
					tipsTxt: "加载失败！",		//弹框提示消息
					//cssData: [{					//shadow 或者 box 的样式设置【可选】
					//	shadow: { 'background-color': 'rgba(0,0,0,0.4)', 'position': 'fixed' }, //指定shadow样式（如果不填，则使用默认样式）
					//	box: { 'box-shadow': '0 0 0 #ccc', 'zoom': '1.3' } //指定box样式（如果不填，则使用默认样式）
					//}],
					buttons: [					//按钮组（最多两个，前两个）（对加载框无效，即 isLoadingDlg=true）
						{
							name: "确定",			//按钮显示名称
							className: "ok",		//按钮class样式（ok,cancel,delete,warn,success）
							click: function () {	//单击按钮所执行的事件（如果不填，则点击后默认隐藏弹框）【可选】
								yDialog.warnDlg('bodyDiv', '警告！', function () {
									yDialog.loadingDlg('bodyDiv', '正在加载中，请稍后...');
									setTimeout(function () {
										yDialog.hide();
									}, 2000);
								});
							}
						},
						{
							name: "警告",
							className: "warn",
							click: function () {
								alert("cancel");
							}
						}
					]
				});
