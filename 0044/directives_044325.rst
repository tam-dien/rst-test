.. file-id: 44325
.. generated: 2025-11-06T03:45:09.093635Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 50%
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_18.png
    :align: center
    :width: 50%

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Important

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_81.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_23.png
    :align: left
    :width: 120px

    Test only.
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. code-block:: yaml

    key: value
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 75%
.. code-block:: yaml

    key: value
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. code-block:: python

    print('hello')
.. figure:: /images/fig_53.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.

.. separator: 4

.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 480px
.. figure:: /images/fig_25.png
    :align: left
    :width: 120px

    Performance case.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_34.png
    :align: right
    :width: 50%

    Demo figure.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_70.png
    :align: center
    :width: 50%

    Performance case.
.. code-block:: yaml

    key: value

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: json

    { "k": "v" }
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_64.png
    :align: left
    :width: 240px

    Test only.
.. note::

