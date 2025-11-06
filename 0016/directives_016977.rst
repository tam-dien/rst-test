.. file-id: 16977
.. generated: 2025-11-06T03:45:04.050005Z

Directive Stress Suite
======================

.. figure:: /images/fig_73.png
    :align: left
    :width: 75%

    Test only.

.. separator: 5

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 50%
.. figure:: /images/fig_52.png
    :align: right
    :width: 75%

    Sample caption.
.. figure:: /images/fig_26.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_23.png
    :align: center
    :width: 50%

    Demo figure.
.. figure:: /images/fig_72.png
    :align: right
    :width: 75%

    Sample caption.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. image:: /images/example_9.png
    :alt: figure
    :align: center
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 50%
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. code-block:: json

    { "k": "v" }
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 240px
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. note::

    Curabitur sodales ligula in libero.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 4

.. image:: /images/example_1.png
    :alt: icon
    :align: left
    :width: 120px
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 240px
.. figure:: /images/fig_36.png
    :align: center
    :width: 240px

    Test only.

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
