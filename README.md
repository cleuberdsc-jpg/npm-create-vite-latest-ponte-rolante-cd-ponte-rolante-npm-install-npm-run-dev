21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68
69
70
71
72
73
74
75
import { useState } from "react";
  }

  function proximaManutencao(data, dias) {
    if (!data || !dias) return "-";
    const d = new Date(data);
    d.setDate(d.getDate() + Number(dias));
    return d.toLocaleDateString();
  }

  return (
    <div className="p-4 max-w-xl mx-auto space-y-4">
      <h1 className="text-xl font-bold">Cadastro de Equipamentos</h1>

      <Card>
        <CardContent className="space-y-2 p-4">
          <div>
            <Label>Nome do Equipamento</Label>
            <Input value={form.nome} onChange={e => setForm({ ...form, nome: e.target.value })} />
          </div>
          <div>
            <Label>TAG</Label>
            <Input value={form.tag} onChange={e => setForm({ ...form, tag: e.target.value })} />
          </div>
          <div>
            <Label>Local</Label>
            <Input value={form.local} onChange={e => setForm({ ...form, local: e.target.value })} />
          </div>
          <div>
            <Label>Periodicidade (dias)</Label>
            <Input type="number" value={form.periodicidade} onChange={e => setForm({ ...form, periodicidade: e.target.value })} />
          </div>
          <div>
            <Label>Última Manutenção</Label>
            <Input type="date" value={form.ultimaManutencao} onChange={e => setForm({ ...form, ultimaManutencao: e.target.value })} />
          </div>
          <Button className="w-full" onClick={adicionarEquipamento}>Adicionar</Button>
        </CardContent>
      </Card>

      <h2 className="text-lg font-semibold">Plano de Manutenção Preventiva</h2>

      {equipamentos.map(eq => (
        <Card key={eq.id} className="shadow">
          <CardContent className="p-4 space-y-1">
            <div className="font-semibold">{eq.nome}</div>
            <div>TAG: {eq.tag}</div>
            <div>Local: {eq.local}</div>
            <div>Próxima manutenção: <b>{proximaManutencao(eq.ultimaManutencao, eq.periodicidade)}</b></div>
          </CardContent>
        </Card>
      ))}
    </div>
  );
}
