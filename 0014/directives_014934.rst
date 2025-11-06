.. file-id: 14934
.. generated: 2025-11-06T03:45:03.655160Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. figure:: /images/fig_96.png
    :align: left
    :width: 120px

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. code-block:: json

    { "k": "v" }

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 480px
.. code-block:: text

    console.log("hello")
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 75%
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_41.png
    :align: center
    :width: 75%

    Sample caption.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_36.png
    :align: center
    :width: 50%

    Sample caption.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_4.png
    :alt: example
    :align: right
    :width: 75%
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: text

    console.log("hello")

.. separator: 9

.. figure:: /images/fig_76.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.

.. separator: 8

.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.

.. separator: 10

.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_34.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.

.. separator: 7

.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_80.png
    :align: center
    :width: 240px

    Caption with *emphasis*.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 120px
.. note::

    Curabitur sodales ligula in libero.

.. separator: 10

.. code-block:: toml

    a = 1
b = 2
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

