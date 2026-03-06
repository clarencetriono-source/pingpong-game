import pygame
from pygame import sprite, transform, image, display, event, key, time, font
from pygame.locals import K_UP, K_DOWN, K_w, K_s, K_q, K_e, K_ESCAPE, QUIT, FULLSCREEN
import random
import json
import os
from enum import Enum

# ============================================================================
# CONFIGURATION
# ============================================================================

CONFIG = {
    "win_width": 600,
    "win_height": 500,
    "paddle_width": 50,
    "paddle_height": 150,
    "ball_size": 50,
    "initial_ball_speed": 3,
    "max_ball_speed": 8,
    "paddle_speed": 4,
    "ai_difficulty": "medium",
    "trail_length": 15,
    "trail_color": (255, 200, 0),
    "background_color": (200, 255, 255),
    "fullscreen": False,
}

SKILLS_CONFIG = {
    "speed_boost": {
        "name": "Speed Boost",
        "key": K_q,
        "cooldown": 600,
        "duration": 180,
        "description": "Increase paddle speed by 50%",
        "color": (100, 200, 255),
    },
    "paddle_grow": {
        "name": "Paddle Grow",
        "key": K_e,
        "cooldown": 600,
        "duration": 150,
        "description": "Enlarge paddle by 50%",
        "color": (100, 255, 100),
    },
    "shield": {
        "name": "Shield",
        "key": pygame.K_r,
        "cooldown": 800,
        "duration": 300,
        "description": "Block one goal attempt",
        "color": (255, 200, 100),
    },
}

AI_SKILLS_CONFIG = {
    "glitch_teleport": {
        "name": "Glitch Teleport",
        "cooldown": 480,
        "duration": 1,
        "description": "Ball teleports",
        "color": (180, 80, 255),
    },
    "overclock": {
        "name": "Overclock",
        "cooldown": 540,
        "duration": 200,
        "description": "Speed surge",
        "color": (255, 160, 0),
    },
    "phase_cloak": {
        "name": "Phase Cloak",
        "cooldown": 600,
        "duration": 180,
        "description": "Ball invisible",
        "color": (80, 80, 200),
    },
    "phantom_ball": {
        "name": "Phantom Ball",
        "cooldown": 700,
        "duration": 240,
        "description": "Fake ball",
        "color": (180, 0, 180),
    },
}

SHOP_ITEMS = {
    "ball_control": {
        "name": "Ball Control",
        "key": pygame.K_z,
        "price": 150,
        "cooldown": 480,
        "duration": 1,
        "description": "Deflect ball",
        "color": (80, 200, 255),
        "icon": "B",
    },
    "time_slow": {
        "name": "Time Slow",
        "key": pygame.K_x,
        "price": 200,
        "cooldown": 600,
        "duration": 180,
        "description": "Slow time",
        "color": (200, 150, 255),
        "icon": "T",
    },
    "shooting_star": {
        "name": "Shooting Star",
        "key": pygame.K_c,
        "price": 250,
        "cooldown": 720,
        "duration": 120,
        "description": "Speed laser",
        "color": (255, 220, 50),
        "icon": "★",
    },
}

KOEN_REWARDS = {
    "easy": {"base": 10, "rally_bonus": 0.5, "combo_bonus": 1},
    "medium": {"base": 25, "rally_bonus": 1.0, "combo_bonus": 2},
    "hard": {"base": 50, "rally_bonus": 2.0, "combo_bonus": 3},
}

# ============================================================================
# GAME STATE ENUM
# ============================================================================

class GameState(Enum):
    MAIN_MENU = 0
    INTRO = 1
    CHARACTER_SELECT = 2
    PRE_MATCH = 3
    PLAYING = 4
    PAUSED = 5
    GAME_OVER = 6
    ENDING = 7
    SHOP = 8

# ============================================================================
# MANAGERS
# ============================================================================

class SaveManager:
    SAVE_FILE = "pong_save.json"

    def __init__(self):
        self.koen = 0
        self.owned_skills = []
        self.load()

    def load(self):
        try:
            if os.path.exists(self.SAVE_FILE):
                with open(self.SAVE_FILE, "r") as f:
                    data = json.load(f)
                self.koen = data.get("koen", 0)
                self.owned_skills = data.get("owned_skills", [])
        except:
            self.koen = 0
            self.owned_skills = []

    def save(self):
        try:
            with open(self.SAVE_FILE, "w") as f:
                json.dump({"koen": self.koen, "owned_skills": self.owned_skills}, f)
        except:
            pass

    def earn_koen(self, amount):
        self.koen += amount
        self.save()

    def buy(self, skill_key):
        item = SHOP_ITEMS.get(skill_key)
        if not item:
            return False, "Unknown skill"
        if skill_key in self.owned_skills:
            return False, "Already owned!"
        if self.koen < item["price"]:
            return False, f"Need {item['price'] - self.koen} more"
        self.koen -= item["price"]
        self.owned_skills.append(skill_key)
        self.save()
        return True, f"Bought {item['name']}!"


class SoundManager:
    def __init__(self):
        self.sounds = {}
        try:
            self.sounds["paddle_hit"] = pygame.mixer.Sound("paddle_hit.wav")
            self.sounds["wall_hit"] = pygame.mixer.Sound("wall_hit.wav")
            self.sounds["score"] = pygame.mixer.Sound("score.wav")
            self.sounds["skill_activate"] = pygame.mixer.Sound("skill_activate.wav")
        except:
            pass

    def play_sound(self, sound_name):
        if sound_name in self.sounds:
            self.sounds[sound_name].play()


class GameManager:
    def __init__(self, single_player=False, multiplayer=False):
        self.state = GameState.MAIN_MENU
        self.player1_score = 0
        self.player2_score = 0
        self.combo_counter = 0
        self.longest_rally = 0
        self.current_rally = 0
        self.single_player = single_player
        self.multiplayer = multiplayer
        self.game_over = False
        self.winner = None
        self.best_of = 3
        self.rounds_won = {"player1": 0, "player2": 0}
        self.ai_difficulty = "medium"
        self.current_opponent_name = "Cyber Runner"
        self.opponents_defeated = []
        self.fake_balls = []
        self.flash_effect = None
        self.overclock_ball_scale = None
        self.speed_x_ref = None
        self.koen_earned_this_match = 0
        self.shop_message = ""
        self.shop_message_timer = 0
        self.shop_cursor = 0

    def reset_ball(self, winner_side):
        global speed_x, speed_y, ball
        ball.reset_position()
        speed_x = CONFIG["initial_ball_speed"] * (1 if winner_side == "left" else -1)
        speed_y = CONFIG["initial_ball_speed"] * random.choice([-0.8, -0.4, 0.4, 0.8])
        self.combo_counter = 0

    def update_score(self, player):
        if player == 1:
            self.player1_score += 1
        else:
            self.player2_score += 1
        self.current_rally = 0

        if self.player1_score >= 11:
            self.rounds_won["player1"] += 1
            self.reset_round()
            if self.rounds_won["player1"] > self.best_of // 2:
                self.end_game("player1")
        elif self.player2_score >= 11:
            self.rounds_won["player2"] += 1
            self.reset_round()
            if self.rounds_won["player2"] > self.best_of // 2:
                self.end_game("player2")

    def reset_round(self):
        global ball
        self.player1_score = 0
        self.player2_score = 0
        self.combo_counter = 0
        self.fake_balls.clear()
        ball.reset_position()

    def full_reset(self):
        global ball
        self.player1_score = 0
        self.player2_score = 0
        self.rounds_won = {"player1": 0, "player2": 0}
        self.combo_counter = 0
        self.longest_rally = 0
        self.current_rally = 0
        self.game_over = False
        self.winner = None
        self.fake_balls = []
        self.flash_effect = None
        self.overclock_ball_scale = None
        ball.reset_position()

    def end_game(self, winner):
        self.state = GameState.GAME_OVER
        self.game_over = True
        self.winner = winner
        if winner == "player1" and self.single_player:
            diff = self.ai_difficulty
            reward_cfg = KOEN_REWARDS.get(diff, KOEN_REWARDS["easy"])
            koen = reward_cfg["base"]
            koen += int(self.longest_rally * reward_cfg["rally_bonus"])
            koen += int(self.combo_counter * reward_cfg["combo_bonus"])
            self.koen_earned_this_match = koen
            save_manager.earn_koen(koen)

    def update_rally(self):
        self.current_rally += 1
        if self.current_rally > self.longest_rally:
            self.longest_rally = self.current_rally

# ============================================================================
# SPRITES
# ============================================================================

class Ball(sprite.Sprite):
    def __init__(self, x, y):
        super().__init__()
        try:
            self.image = transform.scale(image.load("tenis_ball.png"), (CONFIG["ball_size"], CONFIG["ball_size"]))
        except:
            self.image = pygame.Surface((CONFIG["ball_size"], CONFIG["ball_size"]))
            self.image.fill((255, 200, 0))
        
        self.original_image = self.image.copy()
        self.rect = self.image.get_rect(center=(x, y))
        self.trail = []
        self.rotation_angle = 0
        self.invisible = False

    def update_trail(self):
        self.trail.append(self.rect.center)
        if len(self.trail) > CONFIG["trail_length"]:
            self.trail.pop(0)

    def draw_trail(self, surface):
        if self.invisible:
            return
        for i, (x, y) in enumerate(self.trail):
            alpha = int(255 * (i / max(len(self.trail), 1)))
            surf = pygame.Surface((6, 6))
            surf.set_colorkey((0, 0, 0))
            pygame.draw.circle(surf, CONFIG["trail_color"], (3, 3), 3)
            surf.set_alpha(alpha)
            surface.blit(surf, (x - 3, y - 3))

    def rotate(self):
        self.rotation_angle = (self.rotation_angle + 10) % 360
        self.image = transform.rotate(self.original_image, self.rotation_angle)
        self.rect = self.image.get_rect(center=self.rect.center)

    def reset_position(self):
        self.rect.center = (CONFIG["win_width"] // 2, CONFIG["win_height"] // 2)
        self.trail = []
        self.rotation_angle = 0
        self.invisible = False


class Player(sprite.Sprite):
    def __init__(self, x, y, is_ai=False):
        super().__init__()
        try:
            self.image = transform.scale(image.load("racket.png"), 
                                        (CONFIG["paddle_width"], CONFIG["paddle_height"]))
        except:
            self.image = pygame.Surface((CONFIG["paddle_width"], CONFIG["paddle_height"]))
            self.image.fill((100, 100, 100))
        
        self.original_image = self.image.copy()
        self.rect = self.image.get_rect(topleft=(x, y))
        self.original_speed = CONFIG["paddle_speed"]
        self.speed = self.original_speed
        self.is_ai = is_ai
        self.ai_difficulty = "medium"

        self.skill_cooldowns = {s: 0 for s in SKILLS_CONFIG}
        self.skill_ready = {s: True for s in SKILLS_CONFIG}
        self.active_skills = {}
        self.shield_active = False
        self.ai_skill_timer = random.randint(100, 200)

        self.shop_skill_cooldowns = {s: 0 for s in SHOP_ITEMS}
        self.shop_skill_ready = {s: True for s in SHOP_ITEMS}
        self.shop_skill_active = {}
        self.ball_control_armed = False
        self.time_slow_active = False
        self.shooting_star_active = False

        self.ai_special_skills = {
            "easy": ["glitch_teleport"],
            "medium": ["overclock"],
            "hard": ["phase_cloak", "phantom_ball"],
        }
        self.ai_special_cooldowns = {s: 0 for s in AI_SKILLS_CONFIG}
        self.ai_special_ready = {s: True for s in AI_SKILLS_CONFIG}
        self.ai_special_active = {}
        self.ai_special_timer = random.randint(200, 400)

    def update_l(self):
        """Update player 1 (left side)"""
        keys = key.get_pressed()
        if keys[K_w] and self.rect.y > 5:
            self.rect.y -= self.speed
        if keys[K_s] and self.rect.y < CONFIG["win_height"] - 80:
            self.rect.y += self.speed

    def update_r(self, ball):
        """Update player 2 (right side - AI)"""
        if self.is_ai:
            paddle_center = self.rect.centery
            ball_center = ball.rect.centery

            if self.ai_difficulty == "easy":
                reaction_speed = self.speed * 0.6
                error_margin = 50
            elif self.ai_difficulty == "medium":
                reaction_speed = self.speed * 0.85
                error_margin = 20
            else:
                reaction_speed = self.speed
                error_margin = 5

            target = ball_center + random.randint(-error_margin, error_margin)

            if paddle_center < target - 5 and self.rect.y < CONFIG["win_height"] - 80:
                self.rect.y += reaction_speed
            elif paddle_center > target + 5 and self.rect.y > 5:
                self.rect.y -= reaction_speed
        else:
            keys = key.get_pressed()
            if keys[K_UP] and self.rect.y > 5:
                self.rect.y -= self.speed
            if keys[K_DOWN] and self.rect.y < CONFIG["win_height"] - 80:
                self.rect.y += self.speed

    def update_skills(self):
        """Update skill cooldowns"""
        for skill in SKILLS_CONFIG:
            if not self.skill_ready[skill]:
                self.skill_cooldowns[skill] -= 1
                if self.skill_cooldowns[skill] <= 0:
                    self.skill_ready[skill] = True

        for skill in list(self.active_skills.keys()):
            self.active_skills[skill] -= 1
            if self.active_skills[skill] <= 0:
                self.deactivate_skill(skill)
                del self.active_skills[skill]

        for skill in SHOP_ITEMS:
            if not self.shop_skill_ready[skill]:
                self.shop_skill_cooldowns[skill] -= 1
                if self.shop_skill_cooldowns[skill] <= 0:
                    self.shop_skill_ready[skill] = True

        for skill in list(self.shop_skill_active.keys()):
            self.shop_skill_active[skill] -= 1
            if self.shop_skill_active[skill] <= 0:
                self.deactivate_shop_skill(skill)
                del self.shop_skill_active[skill]

    def use_skill(self, skill_name):
        if self.skill_ready[skill_name]:
            cfg = SKILLS_CONFIG[skill_name]
            self.skill_cooldowns[skill_name] = cfg["cooldown"]
            self.skill_ready[skill_name] = False

            if skill_name == "speed_boost":
                self.speed = self.original_speed * 1.5
                self.active_skills[skill_name] = cfg["duration"]
            elif skill_name == "paddle_grow":
                new_h = int(CONFIG["paddle_height"] * 1.5)
                self.image = pygame.Surface((CONFIG["paddle_width"], new_h))
                self.image.fill((100, 100, 100))
                self.rect.height = new_h
                self.active_skills[skill_name] = cfg["duration"]
            elif skill_name == "shield":
                self.shield_active = True
                self.active_skills[skill_name] = cfg["duration"]
            
            sound_manager.play_sound("skill_activate")
            return True
        return False

    def deactivate_skill(self, skill_name):
        if skill_name == "speed_boost":
            self.speed = self.original_speed
        elif skill_name == "paddle_grow":
            self.image = self.original_image.copy()
            self.rect.height = CONFIG["paddle_height"]
        elif skill_name == "shield":
            self.shield_active = False

    def use_shield(self):
        if self.shield_active:
            self.shield_active = False
            if "shield" in self.active_skills:
                del self.active_skills["shield"]
            self.skill_ready["shield"] = False
            self.skill_cooldowns["shield"] = SKILLS_CONFIG["shield"]["cooldown"]
            return True
        return False

    def use_shop_skill(self, skill_key):
        if skill_key not in save_manager.owned_skills:
            return False
        if not self.shop_skill_ready[skill_key]:
            return False

        item = SHOP_ITEMS[skill_key]
        self.shop_skill_cooldowns[skill_key] = item["cooldown"]
        self.shop_skill_ready[skill_key] = False
        sound_manager.play_sound("skill_activate")
        
        if skill_key == "ball_control":
            self.ball_control_armed = True
        elif skill_key == "time_slow":
            self.time_slow_active = True
            self.shop_skill_active[skill_key] = item["duration"]
        elif skill_key == "shooting_star":
            self.shooting_star_active = True
            self.shop_skill_active[skill_key] = item["duration"]

        return True

    def deactivate_shop_skill(self, skill_key):
        if skill_key == "ball_control":
            self.ball_control_armed = False
        elif skill_key == "time_slow":
            self.time_slow_active = False
        elif skill_key == "shooting_star":
            self.shooting_star_active = False

# ============================================================================
# DRAWING FUNCTIONS
# ============================================================================

def draw_main_menu():
    window.fill(CONFIG["background_color"])
    title_font = font.Font(None, 70)
    opt_font = font.Font(None, 40)
    hint_font = font.Font(None, 25)

    title = title_font.render("PONG GAME", True, (255, 200, 0))
    window.blit(title, (CONFIG["win_width"] // 2 - title.get_width() // 2, 50))

    opt1 = opt_font.render("1. Story Mode", True, (100, 200, 255))
    opt2 = opt_font.render("2. Multiplayer", True, (255, 100, 100))
    opt3 = opt_font.render("S. Shop", True, (255, 220, 50))
    window.blit(opt1, (50, 150))
    window.blit(opt2, (50, 220))
    window.blit(opt3, (50, 290))

    koen_text = hint_font.render(f"Koen: {save_manager.koen}", True, (255, 210, 50))
    window.blit(koen_text, (CONFIG["win_width"] - koen_text.get_width() - 15, 15))

    hint = hint_font.render("Press 1, 2, or S", True, (150, 150, 255))
    window.blit(hint, (CONFIG["win_width"] // 2 - hint.get_width() // 2, CONFIG["win_height"] - 40))


def draw_playing():
    window.fill(CONFIG["background_color"])
    
    # Score
    score_font = font.Font(None, 40)
    score_text = score_font.render(f"{game_manager.player1_score} : {game_manager.player2_score}", True, (0, 0, 0))
    window.blit(score_text, (CONFIG["win_width"] // 2 - score_text.get_width() // 2, 10))
    
    # Divider
    for y in range(0, CONFIG["win_height"], 20):
        pygame.draw.line(window, (100, 100, 100), (CONFIG["win_width"] // 2, y), 
                        (CONFIG["win_width"] // 2, y + 10), 2)
    
    # Rally counter
    if game_manager.current_rally > 0:
        rally_font = font.Font(None, 25)
        rally_text = rally_font.render(f"Rally: {game_manager.current_rally}", True, (100, 100, 200))
        window.blit(rally_text, (10, 40))
    
    # Draw sprites
    window.blit(racket1.image, racket1.rect)
    window.blit(racket2.image, racket2.rect)
    ball.draw_trail(window)
    if not ball.invisible:
        window.blit(ball.image, ball.rect)
    
    # Hint
    hint = font.Font(None, 20).render("ESC to Pause | F Fullscreen", True, (150, 150, 150))
    window.blit(hint, (10, CONFIG["win_height"] - 25))


def draw_paused():
    overlay = pygame.Surface((CONFIG["win_width"], CONFIG["win_height"]))
    overlay.set_alpha(128)
    overlay.fill((0, 0, 0))
    window.blit(overlay, (0, 0))

    pause_font = font.Font(None, 60)
    hint_font = font.Font(None, 30)
    
    pause_text = pause_font.render("PAUSED", True, (255, 255, 255))
    window.blit(pause_text, (CONFIG["win_width"] // 2 - pause_text.get_width() // 2, 150))
    
    resume = hint_font.render("Press ESC to Resume", True, (255, 255, 255))
    menu_btn = hint_font.render("Press M to Menu", True, (255, 200, 100))
    window.blit(resume, (CONFIG["win_width"] // 2 - resume.get_width() // 2, 250))
    window.blit(menu_btn, (CONFIG["win_width"] // 2 - menu_btn.get_width() // 2, 320))


def draw_game_over():
    window.fill((20, 20, 50))
    
    title_font = font.Font(None, 60)
    text_font = font.Font(None, 35)
    hint_font = font.Font(None, 25)

    if game_manager.winner == "player1":
        title = title_font.render("VICTORY!", True, (0, 255, 0))
    else:
        title = title_font.render("DEFEAT", True, (255, 0, 0))

    window.blit(title, (CONFIG["win_width"] // 2 - title.get_width() // 2, 80))

    score_text = text_font.render(f"Score: {game_manager.player1_score} - {game_manager.player2_score}", True, (220, 220, 220))
    window.blit(score_text, (CONFIG["win_width"] // 2 - score_text.get_width() // 2, 200))

    rally_text = text_font.render(f"Longest Rally: {game_manager.longest_rally}", True, (100, 200, 200))
    window.blit(rally_text, (CONFIG["win_width"] // 2 - rally_text.get_width() // 2, 270))

    if game_manager.koen_earned_this_match > 0:
        koen_text = text_font.render(f"+ {game_manager.koen_earned_this_match} Koen!", True, (255, 210, 50))
        window.blit(koen_text, (CONFIG["win_width"] // 2 - koen_text.get_width() // 2, 340))

    hint = hint_font.render("Press SPACE to Continue", True, (100, 255, 100))
    window.blit(hint, (CONFIG["win_width"] // 2 - hint.get_width() // 2, CONFIG["win_height"] - 50))


def draw_shop():
    window.fill((10, 15, 35))
    
    title_font = font.Font(None, 50)
    item_font = font.Font(None, 30)
    hint_font = font.Font(None, 20)

    title = title_font.render("SHOP", True, (255, 220, 50))
    window.blit(title, (CONFIG["win_width"] // 2 - title.get_width() // 2, 20))

    koen_text = hint_font.render(f"Koen: {save_manager.koen}", True, (255, 200, 50))
    window.blit(koen_text, (CONFIG["win_width"] // 2 - koen_text.get_width() // 2, 80))

    items = list(SHOP_ITEMS.items())
    y = 130
    for i, (key, item) in enumerate(items):
        owned = key in save_manager.owned_skills
        selected = game_manager.shop_cursor == i
        
        color = (100, 255, 100) if owned else (item["color"] if selected else (200, 200, 200))
        name = item_font.render(f"{item['name']}", True, color)
        window.blit(name, (50, y))
        
        if owned:
            status = hint_font.render("OWNED", True, (100, 255, 100))
        else:
            status = hint_font.render(f"Cost: {item['price']}", True, (255, 220, 50))
        window.blit(status, (350, y))
        
        y += 70

    hint = hint_font.render("UP/DOWN: Navigate | ENTER: Buy | ESC: Back", True, (100, 100, 150))
    window.blit(hint, (CONFIG["win_width"] // 2 - hint.get_width() // 2, CONFIG["win_height"] - 40))


# ============================================================================
# GAME LOGIC
# ============================================================================

def increase_ball_speed():
    global speed_x, speed_y
    if game_manager.current_rally % 5 == 0 and game_manager.current_rally > 0:
        current_speed = (speed_x ** 2 + speed_y ** 2) ** 0.5
        if current_speed > 0:
            multiplier = min(1 + (game_manager.current_rally / 50), 
                           CONFIG["max_ball_speed"] / CONFIG["initial_ball_speed"])
            target = CONFIG["initial_ball_speed"] * multiplier
            if current_speed < target:
                scale = target / current_speed
                speed_x *= scale
                speed_y *= scale


def handle_collision():
    global speed_x, speed_y, ball_prev_x
    
    # Paddle collisions
    if speed_x < 0 and ball.rect.colliderect(racket1.rect):
        if ball_prev_x >= racket1.rect.right:
            speed_x = abs(speed_x)
            ball.rect.left = racket1.rect.right + 1
            game_manager.combo_counter += 1
            sound_manager.play_sound("paddle_hit")
            increase_ball_speed()

    if speed_x > 0 and ball.rect.colliderect(racket2.rect):
        if ball_prev_x <= racket2.rect.left:
            speed_x = -abs(speed_x)
            ball.rect.right = racket2.rect.left - 1
            game_manager.combo_counter += 1
            sound_manager.play_sound("paddle_hit")
            increase_ball_speed()

    # Wall collisions
    if ball.rect.top <= 0 or ball.rect.bottom >= CONFIG["win_height"]:
        speed_y *= -1
        sound_manager.play_sound("wall_hit")

    # Scoring
    if ball.rect.left <= 0:
        sound_manager.play_sound("score")
        if not racket1.use_shield():
            game_manager.update_score(2)
            game_manager.reset_ball("right")
        else:
            ball.reset_position()

    if ball.rect.right >= CONFIG["win_width"]:
        sound_manager.play_sound("score")
        if not racket2.use_shield():
            game_manager.update_score(1)
            game_manager.reset_ball("left")
        else:
            ball.reset_position()


# ============================================================================
# INITIALIZATION
# ============================================================================

pygame.init()
window = display.set_mode((CONFIG["win_width"], CONFIG["win_height"]))
display.set_caption("Pong Game - Clean Version")
clock = time.Clock()
FPS = 60

font.init()
sound_manager = SoundManager()
save_manager = SaveManager()
game_manager = GameManager()

racket1 = Player(30, 200, is_ai=False)
racket2 = Player(CONFIG["win_width"] - 80, 200, is_ai=True)
ball = Ball(CONFIG["win_width"] // 2, CONFIG["win_height"] // 2)

speed_x = CONFIG["initial_ball_speed"]
speed_y = CONFIG["initial_ball_speed"]
ball_prev_x = ball.rect.centerx

# ============================================================================
# MAIN GAME LOOP
# ============================================================================

running = True
while running:
    for e in event.get():
        if e.type == QUIT:
            running = False
        
        if e.type == pygame.KEYDOWN:
            if e.key == pygame.K_f:
                CONFIG["fullscreen"] = not CONFIG["fullscreen"]
                if CONFIG["fullscreen"]:
                    window = display.set_mode((CONFIG["win_width"], CONFIG["win_height"]), FULLSCREEN)
                else:
                    window = display.set_mode((CONFIG["win_width"], CONFIG["win_height"]))

            elif e.key == pygame.K_m:
                if game_manager.state in (GameState.PLAYING, GameState.PAUSED, GameState.GAME_OVER):
                    game_manager = GameManager()
                    game_manager.state = GameState.MAIN_MENU
                    ball.reset_position()

            elif e.key == K_ESCAPE:
                if game_manager.state == GameState.PLAYING:
                    game_manager.state = GameState.PAUSED
                elif game_manager.state == GameState.PAUSED:
                    game_manager.state = GameState.PLAYING

            elif e.key == pygame.K_SPACE:
                if game_manager.state == GameState.GAME_OVER:
                    game_manager.full_reset()
                    game_manager.state = GameState.PLAYING
                    ball.reset_position()

            elif e.key == pygame.K_1 and game_manager.state == GameState.MAIN_MENU:
                game_manager = GameManager(single_player=True)
                game_manager.state = GameState.PLAYING
                racket2.is_ai = True
                racket2.ai_difficulty = "medium"

            elif e.key == pygame.K_2 and game_manager.state == GameState.MAIN_MENU:
                game_manager = GameManager(multiplayer=True)
                game_manager.state = GameState.PLAYING
                racket2.is_ai = False

            elif e.key == pygame.K_s and game_manager.state == GameState.MAIN_MENU:
                game_manager.state = GameState.SHOP
                game_manager.shop_cursor = 0

            elif game_manager.state == GameState.SHOP:
                items = list(SHOP_ITEMS.keys())
                if e.key == K_UP:
                    game_manager.shop_cursor = (game_manager.shop_cursor - 1) % len(items)
                elif e.key == K_DOWN:
                    game_manager.shop_cursor = (game_manager.shop_cursor + 1) % len(items)
                elif e.key == pygame.K_RETURN:
                    item_key = items[game_manager.shop_cursor]
                    ok, msg = save_manager.buy(item_key)
                    game_manager.shop_message = msg
                    game_manager.shop_message_timer = 120
                elif e.key == K_ESCAPE:
                    game_manager.state = GameState.MAIN_MENU

            # Skills
            elif e.key == K_q and game_manager.state == GameState.PLAYING and not game_manager.multiplayer:
                racket1.use_skill("speed_boost")
            elif e.key == K_e and game_manager.state == GameState.PLAYING and not game_manager.multiplayer:
                racket1.use_skill("paddle_grow")
            elif e.key == pygame.K_r and game_manager.state == GameState.PLAYING and not game_manager.multiplayer:
                racket1.use_skill("shield")

    # ── Update ──────────────────────────────────────────────────────────
    if game_manager.state == GameState.PLAYING:
        racket1.update_l()
        racket2.update_r(ball)
        racket1.update_skills()
        racket2.update_skills()

        ball_prev_x = ball.rect.centerx

        # Time slow
        slow = 0.5 if racket1.time_slow_active else 1.0
        ball.rect.x += int(speed_x * slow)
        ball.rect.y += int(speed_y * slow)

        ball.update_trail()
        ball.rotate()
        game_manager.update_rally()

        handle_collision()

    # ── Draw ────────────────────────────────────────────────────────────
    if game_manager.state == GameState.MAIN_MENU:
        draw_main_menu()
    elif game_manager.state == GameState.PLAYING:
        draw_playing()
    elif game_manager.state == GameState.PAUSED:
        draw_playing()
        draw_paused()
    elif game_manager.state == GameState.GAME_OVER:
        draw_game_over()
    elif game_manager.state == GameState.SHOP:
        draw_shop()

    display.update()
    clock.tick(FPS)

pygame.quit()
