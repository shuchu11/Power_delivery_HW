# Problem 1
## (a)
![alt text](image-10.png)
![alt text](<螢幕擷取畫面 2026-11-24 174704.png>)

### 與 Fig. 1-10 比較

最大的差異在於 RL 近似解不會出現負電壓，而課本的曲線在約 0.33 ns 後開始出現負電壓。

當 $L/R=0.1t_r$、$t_r$ 和 $10t_r$ 時，計算得到的最大電壓降分別約為 **100 mV、632 mV 和 952 mV**，其中前兩者與 Fig. 1-10 的標示結果一致。

當 $L/R$ 越小，電壓降波形越接近矩形脈衝；反之，當 $L/R$ 越大，最大電壓降越大，且電壓恢復時間越長。

## (b)
從 Fig. 1-10 可看出，當 t=tr 時電壓壓降並非最大值，而是落在坐大電壓值右側。
意即實際RLC模型所得出的最大電壓降會比 RL 近似解的結果還要小。
![alt text](image-12.png)

## (c)
當 Driver 數量由 1 增加至 100 時，由於共用寄生電感的影響，輸出電壓上升速度變慢，使得訊號到達相同電壓門檻的時間增加。
![alt text](image-13.png)

## (f)

# Problem 2
![alt text](image-5.png)
## (e)
![alt text](image-6.png)
![alt text](image-7.png)

![alt text](image.png)

## (f)
![alt text](image-8.png)
使用兩顆**C1**去偶和電容或兩顆**C2**去偶和電容，且分別並聯在`Power-L1` 與 `L1-L2` 這兩個位置都可以讓 PDN 阻抗低於2歐姆 ( Frequency: 0~700MHz )。

### Schematic

**C1** *2 或 **C2** *2
![alt text](image-3.png)

### Simulation

![alt text](image-2.png)

## (G)
![alt text](image-9.png)

C1放在 `Power-L1`節點 ; C2 放在 `L1-L2`節點
### Schematic
![alt text](<螢幕擷取畫面 2026-11-24 163155.png>)

### Simulation

![alt text](image-4.png)


# Problem 3
## (a)
### Schematic
*S-parameters :* `Start=10 Hz`, `Stop=1 GHz`, `Step=0.001 GHz`

Impedance seen from chip1
![alt text](image-15.png)

Impedance seen from chip2
![alt text](image-17.png)


### Simulation
**mag(Z(1,1))** : impedance seen from chip1 ;\
**mag(Z(2,2))** : impedance seen from chip2 

![alt text](image-14.png)

### (b)
### Schematic

**S-parameters :* `Start=10 Hz`, `Stop=1 GHz`, `Step=0.001 GHz`

Impedance seen from chip1
![alt text](<螢幕擷取畫面 2026-11-25 003523.png>)

Impedance seen from chip2
![alt text](<螢幕擷取畫面 2026-11-25 003858.png>)

#### Simulation
**mag(Z(1,1))** : impedance seen from chip1 ;\
**mag(Z(2,2))** : impedance seen from chip2

![alt text](image-19.png)

