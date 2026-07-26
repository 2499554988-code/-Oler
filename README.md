<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>service.ts - Visual Studio Code</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Consolas,monospace}
body{background:#1e1e18;color:#d4d4d4;height:100vh;overflow:hidden}
.header{height:35px;background:#252526;display:flex;align-items:center;padding:0 10px;border-bottom:1px solid #161616}
.tab{background:#1e1e18;padding:5px 12px;font-size:13px;border-right:1px solid #252526;color:#cccccc}
.container{display:flex;height:calc(100vh - 52px)}
.linenum{width:45px;background:#1e1e18;text-align:right;padding:8px 5px;color:#858585;font-size:14px;user-select:none}
.content{flex:1;padding:8px;font-size:14px;position:relative}
.footer{height:17px;background:#007acc;color:#fff;font-size:12px;padding:0 10px;line-height:17px}
.codeview{display:none;white-space:pre;line-height:1.6}
.gameview{width:100%;height:100%;display:flex;align-items:center;justify-content:center}
.grid{display:grid;grid-template-columns:repeat(4,70px);gap:8px}
.cell{width:70px;height:70px;background:#3c3c3c;display:flex;align-items:center;justify-content:center;font-size:24px;font-weight:bold;border-radius:4px}
.key{color:#569cd6}
.str{color:#ce9178}
.func{color:#dcdcaa}
.com{color:#6a9955}
.type{color:#4ec9b0}
</style>
</head>
<body>
<div class="header">
<div class="tab">service.ts</div>
</div>
<div class="container">
<div class="linenum" id="ln"></div>
<div class="content">
<div class="codeview" id="code"></div>
<div class="gameview" id="game">
<div class="grid" id="grid"></div>
</div>
</div>
</div>
<div class="footer">TypeScript UTF-8 Spaces:4</div>
<script>
//行号渲染
let lnstr="";
for(let i=1;i<=25;i++)lnstr+=i+"\n";
document.getElementById("ln").innerText=lnstr;
//伪装代码文本
const fakecode=`<span class="key">import</span> { <span class="type">DB</span> } <span class="key">from</span> <span class="str">"./database"</span>;
<span class="key">export class</span> <span class="type">UserService</span> {
  <span class="key">private</span> db: <span class="type">DB</span>;
  <span class="com">/** 获取用户基础信息 */</span>
  <span class="key">async</span> <span class="func">getInfo</span>(uid:<span class="type">string</span>):Promise&lt;User> {
    <span class="key">const</span> data = <span class="key">await</span> this.db.query({uid});
    <span class="key">return</span> data;
  }
  <span class="com">/** 更新用户状态 */</span>
  <span class="key">async</span> <span class="func">updateStatus</span>(uid:<span class="type">string</span>,s:<span class="type">number</span>){
    <span class="key">await</span> this.db.update({uid,status:s});
  }
}`;
document.getElementById("code").innerHTML=fakecode;
//2048逻辑
let board=[[0,0,0,0],[0,0,0,0],[0,0,0,0],[0,0,0,0]];
function randpos(){
    let arr=[];
    for(let i=0;i<4;i++)for(let j=0;j<4;j++)if(board[i][j]==0)arr.push([i,j]);
    if(arr.length==0)return;
    let p=arr[Math.floor(Math.random()*arr.length)];
    board[p[0]][p[1]]=Math.random()>0.9?4:2;
}
function render(){
    let html="";
    for(let i=0;i<4;i++){
        for(let j=0;j<4;j++){
            let v=board[i][j];
            html+=`<div class="cell">${v||""}</div>`;
        }
    }
    document.getElementById("grid").innerHTML=html;
}
randpos();randpos();render();
function moveleft(r){
    let arr=r.filter(x=>x>0);
    for(let i=0;i<arr.length-1;i++){
        if(arr[i]==arr[i+1]){arr[i]*=2;arr[i+1]=0;i++;}
    }
    arr=arr.filter(x=>x>0);
    while(arr.length<4)arr.push(0);
    return arr;
}
document.addEventListener("keydown",e=>{
    if(e.key=="Escape"){
        let g=document.getElementById("game");
        let c=document.getElementById("code");
        if(g.style.display=="none"){g.style.display="flex";c.style.display="none";}
        else {g.style.display="none";c.style.display="block";}
        return;
    }
    let cp=JSON.parse(JSON.stringify(board));
    if(e.key=="ArrowLeft")for(let i=0;i<4;i++)board[i]=moveleft(board[i]);
    if(e.key=="ArrowRight")for(let i=0;i<4;i++){board[i]=moveleft(board[i].reverse()).reverse();}
    if(e.key=="ArrowUp"){
        for(let j=0;j<4;j++){
            let col=[board[0][j],board[1][j],board[2][j],board[3][j]];
            col=moveleft(col);
            for(let i=0;i<4;i++)board[i][j]=col[i];
        }
    }
    if(e.key=="ArrowDown"){
        for(let j=0;j<4;j++){
            let col=[board[0][j],board[1][j],board[2][j],board[3][j]].reverse();
            col=moveleft(col).reverse();
            for(let i=0;i<4;i++)board[i][j]=col[i];
        }
    }
    if(JSON.stringify(cp)!==JSON.stringify(board)){randpos();render();}
});
</script>
</body>
</html>
