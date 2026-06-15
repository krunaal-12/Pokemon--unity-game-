# Pokemon--unity-game-
A pokemon-inspired battle system game built in unity 
using UnityEngine;
using UnityEngine.AI;
using System.Collections;
using System.Collections.Generic;

// ==========================================
// 1. DATA STRUCTURES & DATA ARCHITECTURE
// ==========================================

public enum PokemonType { Grass, Fire, Water, Normal, Bug, Poison, Rock, Ground, Flying, Ghost, Psychic, Electric }
public enum GameState { Overworld, BattleSequence }
public enum BattleTurn { PlayerTurn, EnemyTurn, Processing }

[System.Serializable]
public class PokemonMove
{
    public string moveName;
    public PokemonType moveType;
    public int basePower;
    public int accuracy = 100;

    public PokemonMove(string name, PokemonType type, int power, int acc)
    {
        moveName = name;
        moveType = type;
        basePower = power;
        accuracy = acc;
    }
}

public class PokemonData : MonoBehaviour
{
    [Header("Identity & Biome Archetype")]
    public string pokemonName;
    public PokemonType primaryType;
    public PokemonType secondaryType = PokemonType.Normal;
    public GameObject modelPrefab; // The 3D model used for combat/world

    [Header("Base Stats")]
    public int baseMaxHP;
    public int baseAttack;
    public int baseDefense;
    public int baseSpeed;

    [Header("Move Pool")]
    public List<PokemonMove> learnableMoves = new List<PokemonMove>();
}

public class PokemonInstance
{
    public string Name { get; private set; }
    public PokemonType PrimaryType { get; private set; }
    public PokemonType SecondaryType { get; private set; }
    public GameObject ModelPrefab { get; private set; }
    
    public int Level { get; private set; }
    public int CurrentHP { get; set; }
    public int MaxHP { get; private set; }
    public int Attack { get; private set; }
    public int Defense { get; private set; }
    public int Speed { get; private set; }
    public List<PokemonMove> Moves { get; private set; }

    public PokemonInstance(string name, PokemonType pType, PokemonType sType, GameObject prefab, int lvl, int bHP, int bAtk, int bDef, int bSpd, List<PokemonMove> movePool)
    {
        Name = name;
        PrimaryType = pType;
        SecondaryType = sType;
        ModelPrefab = prefab;
        Level = lvl;
        Moves = movePool;

        // Stat calculations balanced off classic RPG progression formulas
        MaxHP = Mathf.FloorToInt((bHP * lvl) / 50f) + lvl + 10;
        Attack = Mathf.FloorToInt((bAtk * lvl) / 50f) + 5;
        Defense = Mathf.FloorToInt((bDef * lvl) / 50f) + 5;
        Speed = Mathf.FloorToInt((bSpd * lvl) / 50f) + 5;

        CurrentHP = MaxHP;
    }
}

// ==========================================
// 2. BIOME ENCOUNTER & AI WANDERING SYSTEM
// ==========================================

[RequireComponent(typeof(NavMeshAgent), typeof(SphereCollider))]
public class BiomeMonsterAI : MonoBehaviour
{
    [Header("Identity Links")]
    public string monsterName = "Charmander";
    public PokemonType mainType = PokemonType.Fire;
    public int spawnLevel = 5;
    public GameObject visualPrefab;

    [Header("Wander Settings")]
    public float wanderRadius = 12f;
    public float wanderTimer = 3.5f;

    private NavMeshAgent agent;
    private float timer;
    private List<PokemonMove> defaultMoves = new List<PokemonMove>();

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();
        timer = wanderTimer;

        // Setting up standard trigger collision profiles for overworld bumping
        SphereCollider col = GetComponent<SphereCollider>();
        col.isTrigger = true;
        col.radius = 1.2f;

        // Generate native biome moveset
        if (mainType == PokemonType.Fire) defaultMoves.Add(new PokemonMove("Ember", PokemonType.Fire, 40, 100));
        else if (mainType == PokemonType.Water) defaultMoves.Add(new PokemonMove("Water Gun", PokemonType.Water, 40, 100));
        else defaultMoves.Add(new PokemonMove("Vine Whip", PokemonType.Grass, 45, 100));
        
        defaultMoves.Add(new PokemonMove("Tackle", PokemonType.Normal, 35, 100));
    }

    void Update()
    {
        if (GameManager.Instance.currentState != GameState.Overworld)
        {
            if(agent.enabled) agent.isStopped = true;
            return;
        }

        if(agent.enabled && agent.isStopped) agent.isStopped = false;

        timer += Time.deltaTime;
        if (timer >= wanderTimer)
        {
            Vector3 randomDirection = Random.insideUnitSphere * wanderRadius;
            randomDirection += transform.position;
            NavMeshHit navHit;
            if (NavMesh.SamplePosition(randomDirection, out navHit, wanderRadius, -1))
            {
                agent.SetDestination(navHit.position);
            }
            timer = 0f;
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player") && GameManager.Instance.currentState == GameState.Overworld)
        {
            PokemonInstance wildInstance = new PokemonInstance(monsterName, mainType, PokemonType.Normal, visualPrefab, spawnLevel, 45, 50, 43, 65, defaultMoves);
            GameManager.Instance.StartBattleSequence(wildInstance, this.gameObject);
        }
    }
}

// ==========================================
// 3. MAIN CORE ENGINE & BATTLE LOGIC HUB
// ==========================================

public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    [Header("System States")]
    public GameState currentState = GameState.Overworld;
    public BattleTurn currentTurn;

    [Header("Global Scene Assignments")]
    public GameObject playerController;
    public Camera overworldCamera;
    public Camera battleCamera;
    public Transform playerCombatSpawn;
    public Transform enemyCombatSpawn;

    // Active Instances
    private PokemonInstance activePlayerPokemon;
    private PokemonInstance activeWildPokemon;
    private GameObject wildOverworldEntityRef;
    private List<GameObject> activeSceneVisuals = new List<GameObject>();

    void Awake()
    {
        if (Instance == null) Instance = this;
        else Destroy(gameObject);
    }

    void Start()
    {
        // Instantiating your standard starting companion setup (Squirtle/Water archetype)
        List<PokemonMove> starterMoves = new List<PokemonMove>
        {
            new PokemonMove("Water Gun", PokemonType.Water, 40, 100),
            new PokemonMove("Tackle", PokemonType.Normal, 35, 100)
        };
        activePlayerPokemon = new PokemonInstance("Squirtle", PokemonType.Water, PokemonType.Normal, null, 5, 44, 48, 65, 43, starterMoves);

        UpdateStateChannels(GameState.Overworld);
    }

    public void StartBattleSequence(PokemonInstance wildPokemon, GameObject overworldTarget)
    {
        activeWildPokemon = wildPokemon;
        wildOverworldEntityRef = overworldTarget;

        UpdateStateChannels(GameState.BattleSequence);
        StartCoroutine(RunBattleIntroLoop());
    }

    private void UpdateStateChannels(GameState state)
    {
        currentState = state;
        if (currentState == GameState.Overworld)
        {
            overworldCamera.gameObject.SetActive(true);
            battleCamera.gameObject.SetActive(false);
            if (playerController != null) playerController.SetActive(true);
        }
        else
        {
            overworldCamera.gameObject.SetActive(false);
            battleCamera.gameObject.SetActive(true);
            if (playerController != null) playerController.SetActive(false);
        }
    }

    private IEnumerator RunBattleIntroLoop()
    {
        wildOverworldEntityRef.SetActive(false);

        // Visual Instantiation Safety Checks
        if (activePlayerPokemon.ModelPrefab != null)
            activeSceneVisuals.Add(Instantiate(activePlayerPokemon.ModelPrefab, playerCombatSpawn.position, playerCombatSpawn.rotation));
        if (activeWildPokemon.ModelPrefab != null)
            activeSceneVisuals.Add(Instantiate(activeWildPokemon.ModelPrefab, enemyCombatSpawn.position, enemyCombatSpawn.rotation));

        Debug.Log($"[BATTLE] A wild {activeWildPokemon.Name} jumped from the biome brush!");
        yield return new WaitForSeconds(1.5f);

        DetermineFirstTurnInitiative();
    }

    private void DetermineFirstTurnInitiative()
    {
        if (activePlayerPokemon.Speed >= activeWildPokemon.Speed)
        {
            PresentPlayerCombatOptions();
        }
        else
        {
            StartCoroutine(ExecuteEnemyAICommand());
        }
    }

    private void PresentPlayerCombatOptions()
    {
        currentTurn = BattleTurn.PlayerTurn;
        Debug.Log($"[YOUR TURN] Choose an Action: Press [1] for {activePlayerPokemon.Moves[0].moveName} || Press [2] for {activePlayerPokemon.Moves[1].moveName}");
    }

    void Update()
    {
        // Monitor key inputs directly when the player controls the battle turn
        if (currentState == GameState.BattleSequence && currentTurn == BattleTurn.PlayerTurn)
        {
            if (Input.GetKeyDown(KeyCode.Alpha1))
            {
                ExecuteActionCycle(activePlayerPokemon.Moves[0]);
            }
            else if (Input.GetKeyDown(KeyCode.Alpha2) && activePlayerPokemon.Moves.Count > 1)
            {
                ExecuteActionCycle(activePlayerPokemon.Moves[1]);
            }
        }
    }

    public void ExecuteActionCycle(PokemonMove selectedMove)
    {
        if (currentTurn != BattleTurn.PlayerTurn) return;
        StartCoroutine(EvaluateTurnResolution(activePlayerPokemon, activeWildPokemon, selectedMove, true));
    }

    private IEnumerator EvaluateTurnResolution(PokemonInstance user, PokemonInstance target, PokemonMove move, bool playerIsUser)
    {
        currentTurn = BattleTurn.Processing;
        Debug.Log($"[COMBAT] {user.Name} unleashed {move.moveName}!");
        yield return new WaitForSeconds(1.2f);

        // Weakness / Resistance Calculation Mapping
        float mod = GetTypeModifier(move.moveType, target.PrimaryType) * GetTypeModifier(move.moveType, target.SecondaryType);
        
        // Formulated Core RPG Damage Calculations
        int dmgCalc = Mathf.RoundToInt((((2f * user.Level / 5f) + 2f) * move.basePower * ((float)user.Attack / target.Defense) / 50f) + 2f);
        dmgCalc = Mathf.RoundToInt(dmgCalc * mod);

        target.CurrentHP = Mathf.Max(0, target.CurrentHP - dmgCalc);

        if (mod > 1.0f) Debug.Log("[COMBAT] Critical hit! The move is super effective!");
        else if (mod < 1.0f && mod > 0f) Debug.Log("[COMBAT] It's not very effective...");

        Debug.Log($"[COMBAT] {target.Name} drops to {target.CurrentHP}/{target.MaxHP} HP.");
        yield return new WaitForSeconds(1.2f);

        if (target.CurrentHP <= 0)
        {
            Debug.Log($"[COMBAT] {target.Name} has fainted!");
            WrapBattleInstance(playerIsUser);
        }
        else
        {
            if (playerIsUser) StartCoroutine(ExecuteEnemyAICommand());
            else PresentPlayerCombatOptions();
        }
    }

    private IEnumerator ExecuteEnemyAICommand()
    {
        currentTurn = BattleTurn.EnemyTurn;
        PokemonMove randomChoice = activeWildPokemon.Moves[Random.Range(0, activeWildPokemon.Moves.Count)];
        yield return StartCoroutine(EvaluateTurnResolution(activeWildPokemon, activePlayerPokemon, randomChoice, false));
    }

    private void WrapBattleInstance(bool playerWonMatch)
    {
        if (playerWonMatch)
        {
            Debug.Log("[VICTORY] You cleared the encounter! Exp distributed to your team.");
            Destroy(wildOverworldEntityRef);
        }
        else
        {
            Debug.Log("[DEFEAT] All your active party members whited out!");
            wildOverworldEntityRef.SetActive(true); // Soft respawn escape safely
        }

        // Wipe combat visual runtime clones clean
        foreach (GameObject visual in activeSceneVisuals) Destroy(visual);
        activeSceneVisuals.Clear();

        UpdateStateChannels(GameState.Overworld);
    }

    private float GetTypeModifier(PokemonType attack, PokemonType defense)
    {
        if (attack == PokemonType.Fire)
        {
            if (defense == PokemonType.Grass) return 2.0f;
            if (defense == PokemonType.Water || defense == PokemonType.Rock) return 0.5f;
        }
        if (attack == PokemonType.Water)
        {
            if (defense == PokemonType.Fire || defense == PokemonType.Ground) return 2.0f;
            if (defense == PokemonType.Grass) return 0.5f;
        }
        if (attack == PokemonType.Grass)
        {
            if (defense == PokemonType.Water || defense == PokemonType.Ground) return 2.0f;
            if (defense == PokemonType.Fire) return 0.5f;
        }
        return 1.0f; 
    }
}
