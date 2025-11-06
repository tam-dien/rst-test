.. file-id: 29057
.. generated: 2025-11-06T03:45:06.242983Z

Directive Stress Suite
======================

.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 8

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_61.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.

.. separator: 1

.. figure:: /images/fig_62.png
    :align: right
    :width: 75%

    Performance case.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 75%
.. code-block:: python
print('no indent under code-block')
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 75%

.. separator: 3

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_30.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_28.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_34.png
    :align: left
    :width: 480px

    Performance case.
.. figure:: /images/fig_15.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 50%
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: bash

    echo hello
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 6

.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 75%
.. note::
