# 這是什麼？

# 誰會需要這個小工具？

# 這能為我做些什麼？

# 範例

# 功能簡介

## IVDataBase
`DB = IVDB(data_path, date=1120, active=800, light='D')：選擇主動區直徑為 800um 的11月20號暗電流量側數據`
### 繪圖
第一張：畫出所有 date=1130，Y=4之暗電流
第二張：同第一張，但排除編號為7與8的曲線
第三張：同第二張，但是將曲線以主動區直徑（active）依序上色，同樣直徑則相同顏色。
第四張：同第三張，但是將曲線標籤加上主動區直徑。
`data_path = '/Users/Ethan/PycharmProjects/Python/Avalanche Photodiode/Experiment/IV'
DB = IVDB(data_path, date=1130, Y=4, light='D')
filter_list = [2, 6, 7, 8, 17, 18, 19, 24, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40]
DB.iv_plot(1, title='All curves')
DB.iv_plot(2, title='All curves, excluding the filter list', except_list=filter_list)
DB.iv_plot(3, title='All curves colored by active size, excluding the filter list', except_list=filter_list, colorparm='active')
plt.show()`
## Statistics