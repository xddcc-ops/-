"""
Poppy Playtime文字冒险游戏
主游戏逻辑模块
"""

import random
import time
import sys
from typing import Dict, List, Optional
from dataclasses import dataclass
from enum import Enum

from .utils import typewriter, clear_screen, play_sound
from .player import Player
from .enemies import HuggyWuggy
from .rooms import Room, RoomType

class GameState(Enum):
    """游戏状态枚举"""
    RUNNING = "running"
    GAME_OVER = "game_over"
    VICTORY = "victory"

@dataclass
class GameConfig:
    """游戏配置"""
    max_health: int = 100
    required_batteries: int = 3
    huggy_spawn_chance: float = 0.3
    escape_chance: float = 0.7

class PoppyPlaytimeGame:
    """
    主游戏类
    管理游戏流程、房间切换和事件触发
    """
    
    def __init__(self, config: Optional[GameConfig] = None):
        self.config = config or GameConfig()
        self.player = Player(max_health=self.config.max_health)
        self.huggy = HuggyWuggy()
        self.current_room: Room = None
        self.game_state = GameState.RUNNING
        self.rooms: Dict[str, Room] = {}
        
        self._init_rooms()
        
    def _init_rooms(self):
        """初始化所有房间"""
        from .rooms import EntranceRoom, HallwayRoom, ReceptionRoom, WorkshopRoom, MonitorRoom
        
        self.rooms = {
            "entrance": EntranceRoom(),
            "hallway": HallwayRoom(),
            "reception": ReceptionRoom(),
            "workshop": WorkshopRoom(),
            "monitor_room": MonitorRoom()
        }
        self.current_room = self.rooms["entrance"]
    
    def show_status(self):
        """显示游戏状态"""
        print("\n" + "=" * 50)
        print(f"❤️ 生命值: {self.player.health}% | 🔦 电池: {self.player.batteries}/{self.config.required_batteries}")
        if self.player.has_grabpack:
            print("🎒 GrabPack: ✓ 已装备")
        if self.player.has_hand_key:
            print("🔑 手形钥匙: ✓ 已获得")
        print(f"😈 Huggy警觉度: {self.huggy.alert_level}/{self.huggy.max_alert}")
        print("=" * 50)
    
    def process_room(self):
        """处理当前房间的逻辑"""
        result = self.current_room.enter(self.player)
        
        if result.get("next_room"):
            self.current_room = self.rooms[result["next_room"]]
        
        # 随机Huggy事件
        if random.random() < self.config.huggy_spawn_chance:
            self.huggy.stalk_player()
            
            if self.huggy.alert_level >= self.huggy.max_alert:
                self.handle_huggy_attack()
    
    def handle_huggy_attack(self):
        """处理Huggy攻击事件"""
        typewriter("\n😱 你听到急促的脚步声！Huggy Wuggy发现你了！")
        play_sound("roar")
        time.sleep(1)
        
        # 躲避判定
        choices = ["向左躲", "向右躲", "蹲下", "向前跑"]
        typewriter(f"\n快速选择躲避方式！({', '.join(choices)})")
        action = input("你的选择: ")
        
        if random.random() < 0.5:
            typewriter("💨 你惊险地躲过了攻击！")
            self.huggy.alert_level = max(0, self.huggy.alert_level - 3)
        else:
            damage = random.randint(20, 40)
            self.player.take_damage(damage)
            typewriter(f"😭 Huggy攻击了你！造成{damage}伤害！")
            
            if self.player.is_dead:
                self.game_state = GameState.GAME_OVER
    
    def check_victory(self):
        """检查胜利条件"""
        if self.player.batteries >= self.config.required_batteries and self.current_room.room_type == RoomType.WORKSHOP:
            # Boss战
            if self.handle_boss_fight():
                self.game_state = GameState.VICTORY
    
    def handle_boss_fight(self) -> bool:
        """处理最终Boss战"""
        typewriter("\n⚔️ 最终对决！")
        
        if random.random() < self.config.escape_chance:
            typewriter("\n🎉 成功！Huggy Wuggy被光线驱退了！")
            typewriter("你找到了出口，逃出了工厂！")
            return True
        else:
            typewriter("\n😭 光线不够强，Huggy扑向了你...")
            self.player.health = 0
            return False
    
    def run(self):
        """主游戏循环"""
        clear_screen()
        self.show_intro()
        
        while self.game_state == GameState.RUNNING:
            self.show_status()
            self.process_room()
            
            if self.player.is_dead:
                self.game_state = GameState.GAME_OVER
            else:
                self.check_victory()
            
            time.sleep(0.5)
        
        self.show_ending()
    
    def show_intro(self):
        """显示游戏介绍"""
        typewriter("=" * 50)
        typewriter("POPPY PLAYTIME - 工厂逃生", 0.05)
        typewriter("=" * 50)
        time.sleep(1)
        
        typewriter("\n你被困在废弃的玩具工厂...")
        typewriter("传闻中，玩具们都活了过来...")
        typewriter("而最可怕的，是那个叫HUGGY WUGGY的怪物...")
        time.sleep(2)
    
    def show_ending(self):
        """显示游戏结局"""
        clear_screen()
        if self.game_state == GameState.VICTORY:
            typewriter("🌟 完美结局 🌟")
            typewriter("\n你成功逃出了Playtime工厂！")
            typewriter("但你永远忘不了黑暗中那双盯着你的眼睛...")
        else:
            typewriter("💀 游戏结束 💀")
            typewriter("\n你没能逃出工厂...")
            typewriter("黑暗中，传来Huggy Wuggy的笑声...")
        
        # 统计信息
        print(f"\n📊 游戏统计:")
        print(f"- 探索房间数: {self.player.rooms_visited}")
        print(f"- 收集电池: {self.player.batteries}/{self.config.required_batteries}")
        print(f"- 最终生命值: {self.player.health}%")

# 游戏入口
def main():
    """游戏入口函数"""
    try:
        game = PoppyPlaytimeGame()
        game.run()
        
        # 重玩逻辑
        play_again = input("\n重新开始？(y/n): ").lower()
        if play_again in ['y', 'yes']:
            main()
    except KeyboardInterrupt:
        print("\n\n游戏被中断...")
        print("你逃出了噩梦！")
    except Exception as e:
        print(f"\n游戏出错: {e}")
        print("请提交Issue: https://github.com/yourusername/PoppyPlaytime-Python/issues")

if __name__ == "__main__":
    main()
